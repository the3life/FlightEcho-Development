***4.0.0-dev.1815***

🚀 New Features & Improvements

🎧 Boris Audio Works Integration
* Added compatibility updates and platform-specific adaptations for Boris Audio Works.
* Improved audio subsystem stability and synchronization.

📒 Flight Log System Overhaul
* Completely redesigned the flight log infrastructure for improved performance and scalability.
* Introduced a new flight recording file format.
* All flight recordings are now stored in a single optimized database file instead of separate recording files.
* Flight recordings can now be opened instantly without loading the entire flight into memory.
* Significantly reduced loading times for large recordings.
* Improved data integrity and long-term storage reliability.

⚡ Replay Performance Enhancements
* Implemented an advanced Read-Ahead Windowed Streaming Cache architecture to provide near-instant access to recordings and smooth playback performance (powered by L0, L1, and L2 caching layers).
* Faster seeking and navigation within recordings.
* Reduced memory consumption during replay operations.
* Improved playback smoothness, especially for long-haul flights.
* Enhanced overall replay responsiveness and stability.

🎨 User Interface Improvements
* Refined and modernized various user interface components.
* Improved navigation and workflow consistency.
* Enhanced readability across multiple screens.
* Optimized window layouts and visual feedback elements.
* General usability and accessibility improvements.

🔧 General Improvements
* Various performance optimizations throughout the application.
* Reduced application startup time.
* Improved resource management and background processing.
* Multiple bug fixes and stability enhancements.
* Internal codebase refactoring to support future features and improvements.
*
🐛 Fixes
* Fixed several issues related to flight recording playback.
* Resolved minor UI inconsistencies.
* Addressed edge cases that could affect recording reliability.
* Improved error handling and recovery mechanisms.