# EduQuest - Gamified Learning Platform for Rural Education

A mobile-friendly, offline-capable educational platform designed to enhance learning outcomes for rural students (grades 6-12) through interactive games and gamification.

## 🎯 MVP Features

1. **Math Quiz Game** - Interactive quiz with three difficulty levels (Easy, Medium, Hard)
2. **Gamification Elements** - Points, levels, badges, streaks, and leaderboard
3. **Multilingual Support** - English and Hindi (expandable)
4. **Offline Functionality** - Works without internet using service workers
5. **Teacher Dashboard** - Analytics to track student progress
6. **Progressive Web App** - Installable on devices like a native app
7. **Responsive Design** - Optimized for low-cost devices

## 🚀 Quick Start

### Option 1: Using Python (Recommended)
```bash
# Navigate to the project directory
cd RuralEduPlatform

# Start a local server (Python 3)
python -m http.server 8000

# Or for Python 2
python -m SimpleHTTPServer 8000

# Open in browser
# Go to: http://localhost:8000
```

### Option 2: Using Node.js
```bash
# Install http-server globally
npm install -g http-server

# Navigate to project directory
cd RuralEduPlatform

# Start server
http-server -p 8000

# Open in browser
# Go to: http://localhost:8000
```

### Option 3: Using Live Server (VS Code)
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## 📱 Installing as PWA (Progressive Web App)

1. Open the app in Chrome or Edge browser
2. Click the install icon in the address bar (or menu > "Install App")
3. The app will be installed and can be opened like a native app

## 🎮 How to Use

### For Students:
1. Open the app and see your stats (Points, Level, Streak)
2. Choose Mathematics from the subject cards
3. Select difficulty level (Easy/Medium/Hard)
4. Answer 10 questions with 30 seconds per question
5. Use power-ups: Skip (3), 50/50 (2), Extra Time (1)
6. Track progress in the Progress section
7. View earned badges in the Badges section
8. Check leaderboard rankings

### For Teachers:
1. Click the teacher icon (👩‍🏫) at bottom-right
2. View class overview and analytics
3. See individual student performance
4. Export data as CSV for reports
5. Filter students by grade or search by name

## 🏗️ Project Structure

```
RuralEduPlatform/
├── index.html          # Main student interface
├── teacher.html        # Teacher dashboard
├── manifest.json       # PWA configuration
├── sw.js              # Service worker for offline
├── css/
│   ├── style.css      # Main styles
│   └── teacher.css    # Teacher dashboard styles
├── js/
│   ├── app.js         # Main application logic
│   ├── game.js        # Math quiz game engine
│   ├── storage.js     # Local data management
│   ├── translations.js # Multilingual support
│   └── teacher.js     # Teacher dashboard logic
├── assets/            # Images and icons (to be added)
└── data/              # Game content (to be added)
```

## 🔧 Technical Details

- **Frontend Only**: No backend required for MVP
- **Local Storage**: All data stored locally on device
- **Offline First**: Works completely offline after first load
- **Mobile Optimized**: Designed for low-cost smartphones
- **Battery Efficient**: Minimal resource usage

## 📊 Performance Metrics

- **Target Load Time**: < 3 seconds on 3G
- **Offline Capable**: 100% functionality without internet
- **Device Support**: Works on devices with 1GB RAM
- **Storage**: < 5MB total app size

## 🚧 Future Enhancements

1. Add Science and Technology modules
2. Backend server for real-time sync
3. More languages (Odia, Bengali, etc.)
4. Voice instructions for better accessibility
5. Peer-to-peer competitions
6. Parent dashboard
7. Content creation tools for teachers
8. Integration with school management systems

## 🤝 Contributing

This is an MVP version. For the full version:
1. Add backend API for data sync
2. Implement real multiplayer features
3. Add more subjects and game types
4. Enhance analytics and reporting
5. Add content management system

## 📄 License

This project is created for the Government of Odisha's Smart Education initiative.

---

**Note**: This is a Minimum Viable Product (MVP) demonstration. For production deployment, additional features like backend integration, user authentication, and data security measures should be implemented.