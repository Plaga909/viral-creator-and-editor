import React, { useState, useEffect, useRef } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, onAuthStateChanged, signInWithCustomToken } from 'firebase/auth';
import { getFirestore, doc, setDoc, getDoc, onSnapshot, collection, addDoc, serverTimestamp, query, where } from 'firebase/firestore';

// --- Helper Components ---

const Icon = ({ name, className }) => {
    const icons = {
        'edit': <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7" />,
        'transcribe': <path d="M19 10v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6" />,
        'viral': <path d="M16 4h2a2 2 0 0 1 2 2v2" />,
        'analytics': <path d="M4 16l4-4 4 4 4-4" />,
        'upload': <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />,
        'user': <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2" />,
        'settings': <path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 0 2l-.15.08a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.1a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.1a2 2 0 0 0 2.73-.73l.22-.38a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1 0-2l.15-.08a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.1a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z" />,
        'check': <path d="M20 6 9 17l-5-5" />,
        'image': <path d="M22 13.5V6a2 2 0 0 0-2-2H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h7.5" />,
        'video': <path d="m22 8-6 4 6 4V8Z" />,
        'trending': <path d="M23 6-6 20-6 6 23 20" />,
        'lightbulb': <path d="M15.5 22a.5.5 0 0 1-.5-.5v-2a.5.5 0 0 1 .5-.5h0a.5.5 0 0 1 .5.5v2a.5.5 0 0 1-.5.5Z" />,
        'rocket': <path d="M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.3.09-3.1a2.44 2.44 0 0 0-3.1-.09z" />,
        'share': <path d="M4 12v8a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-8" />,
        'save': <path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z" />,
        'download': <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />,
    };
    return (
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
            {React.cloneElement(icons[name] || <circle cx="12" cy="12" r="10" />, {})}
            {name === 'viral' && <><path d="M16 8h-2a2 2 0 0 0-2 2v2" /><path d="M22 12a4 4 0 1 1-8 0 4 4 0 0 1 8 0z" /></>}
            {name === 'transcribe' && <><path d="m14.5 2.5 4 4" /><path d="M12 15v-1a2 2 0 0 1 2-2h1" /><path d="M15 12a2 2 0 0 1 2 2v1" /><path d="M12 18a2 2 0 0 0 2 2h1" /><path d="M15 18a2 2 0 0 0 2-2v-1" /></>}
            {name === 'analytics' && <><path d="M18 20V4" /><path d="M12 20V10" /><path d="M6 20V14" /></>}
            {name === 'upload' && <><polyline points="17 8 12 3 7 8" /><line x1="12" y1="3" x2="12" y2="15" /></>}
            {name === 'user' && <><circle cx="12" cy="7" r="4" /></>}
            {name === 'settings' && <circle cx="12" cy="12" r="3" />}
            {name === 'image' && <><circle cx="9" cy="9" r="2" /><path d="m21 15-3.086-3.086a2 2 0 0 0-2.828 0L6 21" /></>}
            {name === 'video' && <rect x="2" y="6" width="14" height="12" rx="2" />}
            {name === 'lightbulb' && <><path d="M8 18h8" /><path d="M8 14h8" /><path d="M10.2 2a8.8 8.8 0 0 1 3.6 0" /><path d="M12 2v4" /><path d="m6.2 4.2 1.4 1.4" /><path d="m16.4 5.6 1.4-1.4" /><path d="M4 10h16" /><path d="M12 12a5 5 0 0 1-5 5h10a5 5 0 0 1-5-5Z" /></>}
            {name === 'rocket' && <><path d="M15.5 15.5c-1-1-1.5-2.5-1.5-4 0-1.5.5-3 1.5-4" /><path d="M22.5 2.5c-1 1-2.5 1.5-4 1.5-1.5 0-3-.5-4-1.5" /></>}
            {name === 'share' && <><polyline points="16 16 12 12 8 16" /><line x1="12" y1="12" x2="12" y2="21" /><path d="M20 6 9 17l-5-5" /></>}
            {name === 'save' && <><path d="M17 21v-8H7v8" /><path d="M7 3v5h8" /></>}
            {name === 'download' && <><polyline points="17 8 12 3 7 8" /><line x1="12" y1="3" x2="12" y2="15" /></>}
        </svg>
    );
};

const Modal = ({ isOpen, onClose, title, children }) => {
    if (!isOpen) return null;

    return (
        <div className="fixed inset-0 bg-black bg-opacity-60 z-50 flex justify-center items-center p-4" onClick={onClose}>
            <div className="bg-gray-800 rounded-2xl shadow-2xl w-full max-w-md m-4" onClick={e => e.stopPropagation()}>
                <div className="p-6 border-b border-gray-700">
                    <h3 className="text-xl font-bold text-white">{title}</h3>
                </div>
                <div className="p-6 text-gray-300">
                    {children}
                </div>
                <div className="p-4 bg-gray-900/50 rounded-b-2xl flex justify-end">
                    <button onClick={onClose} className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-4 rounded-lg transition-colors">
                        Close
                    </button>
                </div>
            </div>
        </div>
    );
};


// --- Main App Components ---

const LoginScreen = ({ onLogin }) => {
    const [isLoading, setIsLoading] = useState(false);
    
    const handleLogin = async () => {
        setIsLoading(true);
        await onLogin();
        // The parent component will handle the user state change
    };

    return (
        <div className="min-h-screen w-full bg-gray-900 text-white flex flex-col justify-center items-center p-4">
            <div className="w-full max-w-sm text-center">
                <div className="mb-8">
                    <Icon name="rocket" className="w-20 h-20 text-indigo-500 mx-auto" />
                    <h1 className="text-4xl font-bold mt-4">Viral Content Creator</h1>
                    <p className="text-gray-400 mt-2">AI-Powered Content Creation & Optimization</p>
                </div>
                <button
                    onClick={handleLogin}
                    disabled={isLoading}
                    className="w-full bg-indigo-600 hover:bg-indigo-700 disabled:bg-indigo-400 text-white font-bold py-3 px-4 rounded-xl transition-all duration-300 transform hover:scale-105"
                >
                    {isLoading ? 'Signing In...' : 'Sign In & Start Creating'}
                </button>
                <p className="text-xs text-gray-500 mt-4">By signing in, you agree to our terms of service.</p>
            </div>
        </div>
    );
};

const ProjectDashboard = ({ projects, onNewProject, onSelectProject, userId }) => {
    const fileInputRef = useRef(null);

    const handleNewProjectClick = () => {
        fileInputRef.current.click();
    };

    const handleFileChange = (event) => {
        const file = event.target.files[0];
        if (file) {
            onNewProject(file);
        }
    };

    return (
        <div className="p-4 md:p-6 space-y-6">
            <div className="flex justify-between items-center">
                 <div>
                    <h2 className="text-2xl font-bold text-white">Projects</h2>
                    <p className="text-sm text-gray-400">Your User ID: {userId}</p>
                </div>
                <input
                    type="file"
                    ref={fileInputRef}
                    onChange={handleFileChange}
                    className="hidden"
                    accept="image/*,video/*"
                />
                <button
                    onClick={handleNewProjectClick}
                    className="flex items-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-4 rounded-lg transition-colors"
                >
                    <Icon name="upload" className="w-5 h-5" />
                    New Project
                </button>
            </div>

            <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
                {projects.length === 0 ? (
                     <div className="col-span-full text-center py-16 px-4 bg-gray-800 rounded-lg">
                        <Icon name="image" className="w-12 h-12 mx-auto text-gray-500"/>
                        <p className="mt-4 text-gray-400">No projects yet. Click 'New Project' to start!</p>
                    </div>
                ) : (
                    projects.map(project => (
                        <div
                            key={project.id}
                            className="bg-gray-800 rounded-lg shadow-lg overflow-hidden cursor-pointer transition-transform transform hover:-translate-y-1"
                            onClick={() => onSelectProject(project)}
                        >
                            <div className="h-40 bg-gray-700 flex items-center justify-center">
                                {project.type?.startsWith('video') ?
                                    <Icon name="video" className="w-16 h-16 text-gray-500" /> :
                                    <Icon name="image" className="w-16 h-16 text-gray-500" />
                                }
                            </div>
                            <div className="p-4">
                                <p className="text-white font-semibold truncate">{project.name}</p>
                                <p className="text-sm text-gray-400 capitalize">{project.status}</p>
                                <p className="text-xs text-gray-500 mt-2">{new Date(project.createdAt?.toDate()).toLocaleString()}</p>
                            </div>
                        </div>
                    ))
                )}
            </div>
        </div>
    );
};

const EditorView = ({ project }) => {
    const [brightness, setBrightness] = useState(100);
    const [contrast, setContrast] = useState(100);
    const [saturation, setSaturation] = useState(100);
    const [removeWatermark, setRemoveWatermark] = useState(false);
    const [enhanceQuality, setEnhanceQuality] = useState(false);

    if (!project) return null;
    
    const mediaUrl = project.url || URL.createObjectURL(project.file);

    return (
        <div className="flex flex-col lg:flex-row gap-6 p-4 md:p-6 h-full overflow-y-auto">
            {/* Media Preview */}
            <div className="flex-grow flex items-center justify-center bg-black rounded-lg overflow-hidden">
                {project.type.startsWith('video') ? (
                    <video
                        src={mediaUrl}
                        controls
                        className="max-w-full max-h-full"
                        style={{ filter: `brightness(${brightness}%) contrast(${contrast}%) saturate(${saturation}%)` }}
                    />
                ) : (
                    <img
                        src={mediaUrl}
                        alt="Preview"
                        className="max-w-full max-h-full"
                        style={{ filter: `brightness(${brightness}%) contrast(${contrast}%) saturate(${saturation}%)` }}
                    />
                )}
            </div>
            {/* Controls */}
            <div className="w-full lg:w-80 bg-gray-800 rounded-lg p-4 space-y-4 flex-shrink-0">
                <h3 className="text-xl font-bold text-white border-b border-gray-700 pb-2">Core Editing</h3>
                
                {/* Sliders */}
                <div className="space-y-4">
                    <div>
                        <label className="text-sm text-gray-300">Brightness: {brightness}%</label>
                        <input type="range" min="0" max="200" value={brightness} onChange={(e) => setBrightness(e.target.value)} className="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer" />
                    </div>
                    <div>
                        <label className="text-sm text-gray-300">Contrast: {contrast}%</label>
                        <input type="range" min="0" max="200" value={contrast} onChange={(e) => setContrast(e.target.value)} className="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer" />
                    </div>
                    <div>
                        <label className="text-sm text-gray-300">Saturation: {saturation}%</label>
                        <input type="range" min="0" max="200" value={saturation} onChange={(e) => setSaturation(e.target.value)} className="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer" />
                    </div>
                </div>

                {/* Toggles */}
                <div className="space-y-3 pt-4 border-t border-gray-700">
                    <h4 className="text-lg font-semibold text-white">AI Tools</h4>
                    <label className="flex items-center justify-between cursor-pointer">
                        <span className="text-gray-300">Remove Watermarks</span>
                        <div className="relative">
                            <input type="checkbox" className="sr-only" checked={removeWatermark} onChange={() => setRemoveWatermark(!removeWatermark)} />
                            <div className={`block ${removeWatermark ? 'bg-indigo-600' : 'bg-gray-600'} w-14 h-8 rounded-full`}></div>
                            <div className={`dot absolute left-1 top-1 bg-white w-6 h-6 rounded-full transition-transform ${removeWatermark ? 'transform translate-x-6' : ''}`}></div>
                        </div>
                    </label>
                    <label className="flex items-center justify-between cursor-pointer">
                        <span className="text-gray-300">Enhance Quality</span>
                        <div className="relative">
                            <input type="checkbox" className="sr-only" checked={enhanceQuality} onChange={() => setEnhanceQuality(!enhanceQuality)} />
                            <div className={`block ${enhanceQuality ? 'bg-indigo-600' : 'bg-gray-600'} w-14 h-8 rounded-full`}></div>
                            <div className={`dot absolute left-1 top-1 bg-white w-6 h-6 rounded-full transition-transform ${enhanceQuality ? 'transform translate-x-6' : ''}`}></div>
                        </div>
                    </label>
                </div>
            </div>
        </div>
    );
};

const TranscribeView = ({ project }) => {
    const [transcript, setTranscript] = useState('');
    const [isTranscribing, setIsTranscribing] = useState(false);

    const handleTranscribe = () => {
        setIsTranscribing(true);
        setTimeout(() => {
            setTranscript("This is a simulated AI-generated transcript of the video's audio content. It demonstrates how speech-to-text functionality would appear in the application. In a real scenario, this would be replaced by an actual transcription from an API.");
            setIsTranscribing(false);
        }, 2000);
    };
    
    if (!project || !project.type.startsWith('video')) {
        return <div className="p-6 text-center text-gray-400">Select a video project to use the transcription feature.</div>;
    }

    return (
        <div className="p-4 md:p-6 space-y-4">
            <h2 className="text-2xl font-bold text-white">Audio Transcription</h2>
            <button
                onClick={handleTranscribe}
                disabled={isTranscribing}
                className="bg-indigo-600 hover:bg-indigo-700 disabled:bg-indigo-400 text-white font-bold py-2 px-4 rounded-lg transition-colors"
            >
                {isTranscribing ? 'Transcribing...' : 'Transcribe Audio with AI'}
            </button>
            <div className="bg-gray-800 rounded-lg p-4 min-h-[200px]">
                <p className="text-gray-300 whitespace-pre-wrap">{transcript || 'Click the button to generate a transcript.'}</p>
            </div>
        </div>
    );
};

const ViralContentView = () => {
    const mockData = {
        headlines: ["You WON'T BELIEVE what happens next! 🤯", "The ultimate hack for [your topic]!", "Is this the end of [industry]? 🧐", "My honest review of [product]... 👀", "Literally everyone is trying this right now."],
        hashtags: {
            high: ["#viral #trending #fyp #explorepage"],
            medium: ["#[yourniche] #tutorial #tipsandtricks #howto"],
            niche: ["#[specifictopic] #[community] #[longtailkeyword]"]
        },
        hooks: ["Stop scrolling! You need to see this.", "Here's a secret they don't want you to know...", "If you only learn one thing today, make it this."],
        strategies: {
            TikTok: "Use a trending sound and keep it under 15 seconds. The first 3 seconds are crucial.",
            Instagram: "Create a high-quality Reel with a clear hook. Use a mix of popular and niche hashtags in the description.",
            YouTube: "Focus on a compelling title and thumbnail. Aim for an 8-10 minute video for better watch time.",
        }
    };
    
    const [generatedContent, setGeneratedContent] = useState(null);

    const generateContent = () => {
        setGeneratedContent(mockData);
    };

    return (
        <div className="p-4 md:p-6 space-y-6 overflow-y-auto">
             <div className="flex justify-between items-center">
                <h2 className="text-2xl font-bold text-white">AI Viral Content Generator</h2>
                 <button onClick={generateContent} className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-4 rounded-lg flex items-center gap-2">
                    <Icon name="lightbulb" className="w-5 h-5"/>
                    Generate Ideas
                </button>
            </div>
            
            {!generatedContent ? (
                 <div className="text-center py-16 px-4 bg-gray-800 rounded-lg">
                    <Icon name="rocket" className="w-12 h-12 mx-auto text-gray-500"/>
                    <p className="mt-4 text-gray-400">Click 'Generate Ideas' to get AI-powered content suggestions.</p>
                </div>
            ) : (
                <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                    {/* Left Column */}
                    <div className="space-y-6">
                        <div className="bg-gray-800 p-4 rounded-lg">
                            <h3 className="font-bold text-lg text-white mb-2">Viral Headlines</h3>
                            <ul className="list-disc list-inside space-y-1 text-gray-300">
                                {generatedContent.headlines.map((h, i) => <li key={i}>{h}</li>)}
                            </ul>
                        </div>
                        <div className="bg-gray-800 p-4 rounded-lg">
                            <h3 className="font-bold text-lg text-white mb-2">Content Hooks & CTAs</h3>
                             <ul className="list-disc list-inside space-y-1 text-gray-300">
                                {generatedContent.hooks.map((h, i) => <li key={i}>{h}</li>)}
                            </ul>
                        </div>
                    </div>
                    {/* Right Column */}
                    <div className="space-y-6">
                        <div className="bg-gray-800 p-4 rounded-lg">
                            <h3 className="font-bold text-lg text-white mb-2">Trending Hashtags</h3>
                            <div className="space-y-2">
                                <div><strong className="text-indigo-400">High Reach:</strong> <p className="text-sm text-gray-300 inline">{generatedContent.hashtags.high}</p></div>
                                <div><strong className="text-indigo-400">Medium Reach:</strong> <p className="text-sm text-gray-300 inline">{generatedContent.hashtags.medium}</p></div>
                                <div><strong className="text-indigo-400">Niche:</strong> <p className="text-sm text-gray-300 inline">{generatedContent.hashtags.niche}</p></div>
                            </div>
                        </div>
                         <div className="bg-gray-800 p-4 rounded-lg">
                            <h3 className="font-bold text-lg text-white mb-2">Platform Strategies</h3>
                             <div className="space-y-2">
                                 <div><strong className="text-indigo-400">TikTok:</strong> <p className="text-sm text-gray-300 inline">{generatedContent.strategies.TikTok}</p></div>
                                 <div><strong className="text-indigo-400">Instagram:</strong> <p className="text-sm text-gray-300 inline">{generatedContent.strategies.Instagram}</p></div>
                                 <div><strong className="text-indigo-400">YouTube:</strong> <p className="text-sm text-gray-300 inline">{generatedContent.strategies.YouTube}</p></div>
                             </div>
                        </div>
                    </div>
                </div>
            )}
        </div>
    );
};

const AnalyticsView = () => {
    // Mock data
    const performanceData = {
        views: '1.2M', likes: '89.k', shares: '12.k', comments: '1.5k', saves: '22.k',
        engagementRate: '7.8%',
        platforms: [
            { name: 'TikTok', views: 800000, color: 'bg-cyan-400' },
            { name: 'Instagram', views: 350000, color: 'bg-pink-500' },
            { name: 'YouTube', views: 50000, color: 'bg-red-600' }
        ],
        history: [
            { day: 'Mon', views: 50000 }, { day: 'Tue', views: 75000 }, { day: 'Wed', views: 60000 },
            { day: 'Thu', views: 120000 }, { day: 'Fri', views: 250000 }, { day: 'Sat', views: 400000 }, { day: 'Sun', views: 245000 },
        ]
    };

    return (
        <div className="p-4 md:p-6 space-y-6 overflow-y-auto">
            <h2 className="text-2xl font-bold text-white">Performance Analytics</h2>
            
            {/* Key Metrics */}
            <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-4">
                <div className="bg-gray-800 p-4 rounded-lg text-center"><p className="text-2xl font-bold text-white">{performanceData.views}</p><p className="text-sm text-gray-400">Views</p></div>
                <div className="bg-gray-800 p-4 rounded-lg text-center"><p className="text-2xl font-bold text-white">{performanceData.likes}</p><p className="text-sm text-gray-400">Likes</p></div>
                <div className="bg-gray-800 p-4 rounded-lg text-center"><p className="text-2xl font-bold text-white">{performanceData.shares}</p><p className="text-sm text-gray-400">Shares</p></div>
                <div className="bg-gray-800 p-4 rounded-lg text-center"><p className="text-2xl font-bold text-white">{performanceData.comments}</p><p className="text-sm text-gray-400">Comments</p></div>
                <div className="bg-gray-800 p-4 rounded-lg text-center"><p className="text-2xl font-bold text-white">{performanceData.engagementRate}</p><p className="text-sm text-gray-400">Engagement</p></div>
            </div>

            {/* Platform Breakdown */}
            <div className="bg-gray-800 p-4 rounded-lg">
                <h3 className="font-bold text-lg text-white mb-3">Platform Breakdown</h3>
                <div className="space-y-3">
                    {performanceData.platforms.map(p => (
                        <div key={p.name}>
                            <div className="flex justify-between text-sm mb-1">
                                <span className="text-gray-300">{p.name}</span>
                                <span className="text-gray-400">{p.views.toLocaleString()} views</span>
                            </div>
                            <div className="w-full bg-gray-700 rounded-full h-2.5">
                                <div className={`${p.color} h-2.5 rounded-full`} style={{ width: `${(p.views / 1200000) * 100}%` }}></div>
                            </div>
                        </div>
                    ))}
                </div>
            </div>

            {/* Historical Data Chart */}
             <div className="bg-gray-800 p-4 rounded-lg">
                <h3 className="font-bold text-lg text-white mb-4">Views This Week</h3>
                <div className="flex items-end justify-between h-48">
                    {performanceData.history.map(h => (
                        <div key={h.day} className="flex flex-col items-center w-1/7">
                            <div className="w-full bg-indigo-500 rounded-t-md" style={{ height: `${(h.views / 400000) * 100}%` }}></div>
                            <p className="text-xs mt-1 text-gray-400">{h.day}</p>
                        </div>
                    ))}
                </div>
            </div>
        </div>
    );
};


// --- App Container ---

const App = () => {
    // --- State Management ---
    const [user, setUser] = useState(null);
    const [userId, setUserId] = useState(null);
    const [isAuthReady, setIsAuthReady] = useState(false);
    
    const [projects, setProjects] = useState([]);
    const [currentProject, setCurrentProject] = useState(null);
    const [activeTab, setActiveTab] = useState('edit'); // edit, transcribe, viral, analytics

    const [db, setDb] = useState(null);
    const [auth, setAuth] = useState(null);
    
    const [isSaving, setIsSaving] = useState(false);
    const [showExportModal, setShowExportModal] = useState(false);
    
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-viral-app';

    // --- Firebase Initialization and Auth ---
    useEffect(() => {
        try {
            const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
            if (Object.keys(firebaseConfig).length > 0) {
                const app = initializeApp(firebaseConfig);
                const authInstance = getAuth(app);
                const dbInstance = getFirestore(app);
                setAuth(authInstance);
                setDb(dbInstance);

                const unsubscribe = onAuthStateChanged(authInstance, async (user) => {
                    if (user) {
                        setUser(user);
                        setUserId(user.uid);
                    }
                    setIsAuthReady(true);
                });
                return () => unsubscribe();
            } else {
                 setIsAuthReady(true); // Proceed without firebase if config is missing
            }
        } catch(e) {
            console.error("Firebase init error:", e);
            setIsAuthReady(true);
        }
    }, []);

    const handleLogin = async () => {
        if (!auth) return;
        try {
             if (typeof __initial_auth_token !== 'undefined') { 
                await signInWithCustomToken(auth, __initial_auth_token); 
            } else { 
                await signInAnonymously(auth); 
            }
        } catch(e) {
            console.error("Anonymous sign-in failed:", e);
        }
    };
    
    // --- Firestore Data Sync ---
    useEffect(() => {
        if (!db || !userId) return;

        const projectsCollectionPath = `/artifacts/${appId}/users/${userId}/projects`;
        const q = query(collection(db, projectsCollectionPath));
        
        const unsubscribe = onSnapshot(q, (querySnapshot) => {
            const projectsData = [];
            querySnapshot.forEach((doc) => {
                projectsData.push({ id: doc.id, ...doc.data() });
            });
            setProjects(projectsData.sort((a,b) => b.createdAt - a.createdAt));
        }, (error) => {
            console.error("Error fetching projects:", error);
        });

        return () => unsubscribe();

    }, [db, userId, appId]);

    // --- App Logic ---
    const handleNewProject = async (file) => {
        if (!db || !userId) {
            // Handle offline case
            const newProject = {
                id: `local-${Date.now()}`,
                name: file.name,
                type: file.type,
                status: 'draft',
                createdAt: { toDate: () => new Date() },
                file: file,
                url: URL.createObjectURL(file),
            };
            setProjects(prev => [newProject, ...prev]);
            setCurrentProject(newProject);
            return;
        }

        const newProjectData = {
            name: file.name,
            type: file.type,
            status: 'draft',
            createdAt: serverTimestamp(),
        };

        try {
            const projectsCollectionPath = `/artifacts/${appId}/users/${userId}/projects`;
            const docRef = await addDoc(collection(db, projectsCollectionPath), newProjectData);
            // We don't upload the file here, just create the record.
            // In a real app, we'd upload to Firebase Storage and save the URL.
            // For this prototype, we'll handle it locally.
             const newProject = {
                id: docRef.id,
                ...newProjectData,
                createdAt: { toDate: () => new Date() },
                file: file
            };
            setCurrentProject(newProject);
        } catch (error) {
            console.error("Error creating new project:", error);
        }
    };
    
    const handleSelectProject = (project) => {
        setCurrentProject(project);
        setActiveTab('edit');
    };
    
    const handleBackToDashboard = () => {
        setCurrentProject(null);
    };

    const handleSave = async () => {
        if (!currentProject || !db || !userId) return;
        setIsSaving(true);
        const projectDocPath = `/artifacts/${appId}/users/${userId}/projects/${currentProject.id}`;
        // In a real app, this would contain the edits
        const updatedData = { status: 'edited' }; 
        try {
            await setDoc(doc(db, projectDocPath), updatedData, { merge: true });
        } catch (error) {
            console.error("Error saving project:", error);
        } finally {
            setIsSaving(false);
        }
    };

    const handleExport = () => {
        // Simulate export process
        console.log("Exporting project...");
        setShowExportModal(true);
    };

    // --- Render Logic ---

    if (!isAuthReady) {
        return <div className="bg-gray-900 min-h-screen flex items-center justify-center text-white">Loading...</div>;
    }

    if (!user) {
        return <LoginScreen onLogin={handleLogin} />;
    }

    const TABS = [
        { id: 'edit', icon: 'edit', label: 'Edit' },
        { id: 'transcribe', icon: 'transcribe', label: 'Transcribe' },
        { id: 'viral', icon: 'viral', label: 'Viral Content' },
        { id: 'analytics', icon: 'analytics', label: 'Analytics' },
    ];
    
    return (
        <div className="bg-gray-900 text-white min-h-screen flex flex-col font-sans">
             <Modal isOpen={showExportModal} onClose={() => setShowExportModal(false)} title="Export Project">
                <p>Your media is being processed in the cloud.</p>
                <p className="mt-2">You can export in original quality or optimized for social media.</p>
                <div className="flex gap-4 mt-6">
                    <button className="flex-1 bg-gray-700 hover:bg-gray-600 p-3 rounded-lg">Original Quality</button>
                    <button className="flex-1 bg-indigo-600 hover:bg-indigo-500 p-3 rounded-lg">Social Media</button>
                </div>
            </Modal>
            
            {/* Header */}
            <header className="bg-gray-900/80 backdrop-blur-sm border-b border-gray-700 p-3 flex justify-between items-center sticky top-0 z-10">
                <div className="flex items-center gap-3">
                    {currentProject ? (
                        <button onClick={handleBackToDashboard} className="text-gray-400 hover:text-white">&larr; Dashboard</button>
                    ) : (
                         <div className="flex items-center gap-2">
                            <Icon name="rocket" className="w-6 h-6 text-indigo-500" />
                            <h1 className="text-lg font-bold">Viral Content Creator</h1>
                        </div>
                    )}
                </div>
                 {currentProject && (
                    <div className="flex items-center gap-2">
                        <button onClick={handleSave} disabled={isSaving} className="bg-gray-700 hover:bg-gray-600 text-white font-bold py-2 px-3 rounded-lg flex items-center gap-2 text-sm">
                            <Icon name="save" className="w-4 h-4" />{isSaving ? 'Saving...' : 'Save'}
                        </button>
                        <button onClick={handleExport} className="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-3 rounded-lg flex items-center gap-2 text-sm">
                            <Icon name="download" className="w-4 h-4" />Export
                        </button>
                    </div>
                 )}
            </header>

            <main className="flex-grow flex flex-col md:flex-row">
                {/* Main Content Area */}
                <div className="flex-grow h-[calc(100vh-110px)] md:h-auto">
                    {!currentProject ? (
                        <ProjectDashboard projects={projects} onNewProject={handleNewProject} onSelectProject={handleSelectProject} userId={userId} />
                    ) : (
                        <>
                         {activeTab === 'edit' && <EditorView project={currentProject} />}
                         {activeTab === 'transcribe' && <TranscribeView project={currentProject} />}
                         {activeTab === 'viral' && <ViralContentView />}
                         {activeTab === 'analytics' && <AnalyticsView />}
                        </>
                    )}
                </div>

                {/* Bottom Navigation (Mobile) / Side Navigation (Desktop) */}
                 {currentProject && (
                    <nav className="bg-gray-800 border-t md:border-t-0 md:border-l border-gray-700 p-2 md:p-4">
                        <ul className="flex justify-around md:flex-col md:space-y-4">
                            {TABS.map(tab => (
                                <li key={tab.id}>
                                    <button
                                        onClick={() => setActiveTab(tab.id)}
                                        className={`flex flex-col items-center justify-center p-2 rounded-lg w-20 h-16 md:w-full md:flex-row md:justify-start md:gap-3 transition-colors ${activeTab === tab.id ? 'bg-indigo-600 text-white' : 'text-gray-400 hover:bg-gray-700 hover:text-white'}`}
                                    >
                                        <Icon name={tab.icon} className="w-6 h-6" />
                                        <span className="text-xs mt-1 md:mt-0 md:text-sm">{tab.label}</span>
                                    </button>
                                </li>
                            ))}
                        </ul>
                    </nav>
                 )}
            </main>
        </div>
    );
};

export default App;
