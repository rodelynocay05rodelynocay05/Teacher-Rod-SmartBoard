# Teacher-Rod-SmartBoard<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smartboard Interface</title>
    <link rel="stylesheet" href="css/style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <div class="smartboard-container">
        <!-- Main Content Area -->
        <main class="main-content">
            <div class="lesson-display" id="lessonDisplay">
                <div class="welcome-message">
                    <h1>Welcome to Your Smartboard</h1>
                    <p>Select a lesson stage from below to begin</p>
                </div>
            </div>

            <!-- Lesson Flow Panel (Bottom Center) -->
            <div class="lesson-flow">
                <div class="lesson-stages">
                    <button class="lesson-btn" data-stage="warmup" data-title="Warm-up">
                        <i class="fas fa-sun"></i>
                        <span>Warm-up</span>
                    </button>
                    <button class="lesson-btn" data-stage="review" data-title="Review">
                        <i class="fas fa-redo"></i>
                        <span>Review</span>
                    </button>
                    <button class="lesson-btn" data-stage="prior-knowledge" data-title="Prior Knowledge">
                        <i class="fas fa-lightbulb"></i>
                        <span>Prior Knowledge</span>
                    </button>
                    <button class="lesson-btn" data-stage="lesson" data-title="Lesson of the Day">
                        <i class="fas fa-book"></i>
                        <span>Lesson</span>
                    </button>
                    <button class="lesson-btn" data-stage="practice" data-title="Practice">
                        <i class="fas fa-pencil-alt"></i>
                        <span>Practice</span>
                    </button>
                    <button class="lesson-btn" data-stage="assessment" data-title="Assessment">
                        <i class="fas fa-clipboard-check"></i>
                        <span>Assessment</span>
                    </button>
                    <button class="lesson-btn" data-stage="wrapup" data-title="Wrap Up">
                        <i class="fas fa-gift"></i>
                        <span>Wrap Up</span>
                    </button>
                </div>
            </div>
        </main>

        <!-- Right Sidebar -->
        <aside class="right-sidebar">
            <div class="sidebar-icons">
                <!-- Settings -->
                <button class="sidebar-btn" id="settingsBtn" title="Settings">
                    <i class="fas fa-cog"></i>
                    <span class="tooltip">Settings</span>
                </button>

                <!-- Background -->
                <button class="sidebar-btn" id="backgroundBtn" title="Background">
                    <i class="fas fa-image"></i>
                    <span class="tooltip">Background</span>
                </button>

                <!-- Music -->
                <button class="sidebar-btn" id="musicBtn" title="Music">
                    <i class="fas fa-music"></i>
                    <span class="tooltip">Music</span>
                </button>

                <!-- Video -->
                <button class="sidebar-btn" id="videoBtn" title="Video">
                    <i class="fas fa-video"></i>
                    <span class="tooltip">Video</span>
                </button>

                <!-- Quiet Time -->
                <button class="sidebar-btn" id="quietTimeBtn" title="Quiet Time">
                    <i class="fas fa-volume-mute"></i>
                    <span class="tooltip">Quiet Time</span>
                </button>

                <!-- Timer -->
                <button class="sidebar-btn" id="timerBtn" title="Timer">
                    <i class="fas fa-hourglass-end"></i>
                    <span class="tooltip">Timer</span>
                </button>

                <!-- Volume -->
                <button class="sidebar-btn" id="volumeBtn" title="Volume">
                    <i class="fas fa-volume-up"></i>
                    <span class="tooltip">Volume</span>
                </button>
            </div>
        </aside>
    </div>

    <!-- Modals -->
    <!-- Settings Modal -->
    <div class="modal" id="settingsModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Settings</h2>
                <button class="close-btn">&times;</button>
            </div>
            <div class="modal-body">
                <div class="settings-section">
                    <h3>Lesson Flow Links</h3>
                    <div id="lessonLinksContainer"></div>
                    <button class="btn btn-primary" id="saveLessonLinksBtn">Save Links</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Background Modal -->
    <div class="modal" id="backgroundModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Background Settings</h2>
                <button class="close-btn">&times;</button>
            </div>
            <div class="modal-body">
                <div class="settings-section">
                    <h3>Upload Background Image</h3>
                    <input type="file" id="backgroundUpload" accept="image/*">
                    <div id="backgroundPreview" class="preview-container"></div>
                    <button class="btn btn-primary" id="applyBackgroundBtn">Apply Background</button>
                </div>
                <div class="settings-section">
                    <h3>Color Theme</h3>
                    <div class="color-picker-group">
                        <label>Primary Color</label>
                        <input type="color" id="primaryColor" value="#FFB6D9">
                        <label>Secondary Color</label>
                        <input type="color" id="secondaryColor" value="#D4AEDD">
                        <label>Background Color</label>
                        <input type="color" id="bgColor" value="#F9F7F4">
                        <button class="btn btn-primary" id="applyColorsBtn">Apply Colors</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Music Modal -->
    <div class="modal" id="musicModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Music Manager</h2>
                <button class="close-btn">&times;</button>
            </div>
            <div class="modal-body">
                <div class="settings-section">
                    <h3>Upload Music</h3>
                    <input type="file" id="musicUpload" accept="audio/*">
                    <div id="musicList" class="file-list"></div>
                </div>
                <div class="settings-section">
                    <h3>Music Player</h3>
                    <audio id="audioPlayer" controls></audio>
                </div>
            </div>
        </div>
    </div>

    <!-- Video Modal -->
    <div class="modal" id="videoModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Video Manager</h2>
                <button class="close-btn">&times;</button>
            </div>
            <div class="modal-body">
                <div class="settings-section">
                    <h3>Upload Video</h3>
                    <input type="file" id="videoUpload" accept="video/*">
                    <div id="videoList" class="file-list"></div>
                </div>
                <div class="settings-section">
                    <h3>Video Player</h3>
                    <video id="videoPlayer" width="400" controls></video>
                </div>
            </div>
        </div>
    </div>

    <!-- Quiet Time Modal -->
    <div class="modal" id="quietTimeModal">
        <div class="modal-content modal-large">
            <div class="modal-header">
                <h2>Quiet Time</h2>
                <button class="close-btn">&times;</button>
            </div>
            <div class="modal-body">
                <iframe src="https://noise-meter-mio.classroomzen.com/" width="100%" height="500px" frameborder="0" allow="microphone"></iframe>
            </div>
        </div>
    </div>

    <!-- Timer Modal -->
    <div class="modal" id="timerModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Timer</h2>
                <button class="close-btn">&times;</button>
            </div>
            <div class="modal-body">
                <div class="timer-container">
                    <div class="timer-display" id="timerDisplay">00:00</div>
                    <div class="timer-controls">
                        <div class="input-group">
                            <label>Minutes</label>
                            <input type="number" id="timerMinutes" min="0" max="99" value="0">
                        </div>
                        <div class="input-group">
                            <label>Seconds</label>
                            <input type="number" id="timerSeconds" min="0" max="59" value="0">
                        </div>
                    </div>
                    <div class="timer-buttons">
                        <button class="btn btn-primary" id="startTimerBtn">Start</button>
                        <button class="btn btn-secondary" id="stopTimerBtn">Stop</button>
                        <button class="btn btn-secondary" id="resetTimerBtn">Reset</button>
                    </div>
                    <div id="bombAnimation" class="bomb-animation"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- Volume Modal -->
    <div class="modal" id="volumeModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Volume Control</h2>
                <button class="close-btn">&times;</button>
            </div>
            <div class="modal-body">
                <div class="volume-container">
                    <div class="volume-display">
                        <i class="fas fa-volume-mute"></i>
                        <div class="volume-slider-wrapper">
                            <input type="range" id="volumeSlider" min="0" max="100" value="70">
                        </div>
                        <i class="fas fa-volume-up"></i>
                    </div>
                    <div class="volume-percentage" id="volumePercentage">70%</div>
                </div>
            </div>
        </div>
    </div>

    <script src="js/main.js"></script>
    <script src="js/timer.js"></script>
    <script src="js/background.js"></script>
    <script src="js/uploads.js"></script>
</body>
</html>
