# MindWell - Mental Health & Wellness App

A fully functional progressive web app (PWA) designed to help users manage stress, depression, and overall mental health. The app includes interactive games, breathing exercises, mood tracking, and journaling features.

## Features

### 🎯 Core Features
- **Mood Tracking**: Daily mood check-ins with emoji-based ratings
- **Streak Counter**: Track consecutive days of mood logging
- **Statistics**: View your mood history and wellness progress
- **Responsive Design**: Works on all device sizes
- **Professional UI**: Modern gradient colors and smooth animations

### 🎮 Interactive Games
1. **Memory Match Game** - Improve focus and concentration by matching symbols
2. **Breathing Exercise** - 5-minute guided breathing session with visual feedback
3. **Color Match Game** - Test your reaction time and accuracy

### 📔 Journal Section
- Write daily journal entries
- Store emotions and thoughts
- View recent entries
- Delete entries when needed

### 👤 User Profile & Settings
- Save personal information (name, email, age)
- View comprehensive mood history
- Export data as JSON
- Clear all data option

### 💾 Data Management
- Local storage for offline access
- Service worker support
- Automatic data persistence
- Export/backup functionality

## Technical Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Storage**: LocalStorage API
- **Offline Support**: Service Workers
- **Progressive Enhancement**: PWA capabilities

## Installation

### Option 1: Web Browser
1. Open `index.html` in any modern web browser
2. The app will work immediately
3. For offline support, the browser will cache the app

### Option 2: Install as App (Desktop/Mobile)

**On Chrome/Edge:**
1. Open the app in your browser
2. Click the install icon in the address bar (or menu)
3. Select "Install" when prompted

**On iPhone/iPad (Safari):**
1. Open the app in Safari
2. Tap the Share button
3. Select "Add to Home Screen"

**On Android:**
1. Open the app in Chrome
2. Tap the menu (three dots)
3. Select "Install app" or "Add to Home screen"

## File Structure

```
website/
├── index.html              # Main application file (recommended)
├── MindWell.html          # Alternative name
├── manifest.json          # PWA manifest
├── sw.js                  # Service worker for offline support
└── README.md              # This file
```

## Converting to Mobile App (Play Store)

### Using Capacitor (Recommended)

1. **Install Node.js** and npm from nodejs.org

2. **Create a new Capacitor project:**
```bash
npm install -g @capacitor/cli
npx cap create mindwell android
cd mindwell
npm install @capacitor/core @capacitor/android
```

3. **Copy web files:**
```bash
cp index.html www/
cp manifest.json www/
cp sw.js www/
```

4. **Add Android platform:**
```bash
npx cap add android
```

5. **Build and sync:**
```bash
npx cap sync
npx cap open android
```

### Using Android Studio

1. Open the generated `android` folder in Android Studio
2. Update `AndroidManifest.xml` with app details
3. Add icons and splash screens in `res/` folders
4. Build APK using Build → Build Bundle(s)/APK(s)

### Using PhoneGap Build

1. Create an account at https://build.phonegap.com
2. Upload your project as a ZIP file
3. Build for Android platform
4. Download the APK or AAB file

## Play Store Submission Checklist

### Required Files
- [ ] App icon (512x512 px minimum)
- [ ] Feature graphics (1024x500 px)
- [ ] Screenshots (at least 2, up to 8)
- [ ] App description (80 characters)
- [ ] Full description (4000 characters max)
- [ ] Privacy policy URL

### App Details
- [ ] App name: MindWell
- [ ] Package name: com.mindwell.app
- [ ] Version: 1.0.0
- [ ] Category: Health & Fitness
- [ ] Rating: 4+ (Teen and up)

### Required Permissions
- [ ] INTERNET
- [ ] ACCESS_NETWORK_STATE
- [ ] USE_FULL_SCREEN_INTENT (for notifications)

### Privacy & Compliance
- [ ] Privacy Policy (required)
- [ ] Terms of Service (recommended)
- [ ] Data safety info
- [ ] Declare health features if applicable

## Building APK/AAB

### Using Android Studio:
1. Build → Build Bundle(s)/APK(s) → Build APK(s)
2. Navigate to `app/release/` folder
3. Sign the APK with your key

### Using Command Line:
```bash
./gradlew assembleRelease
```

## App Metrics to Track

- User engagement (session duration)
- Daily active users
- Mood tracking consistency
- Game completion rates
- Journal entries per user

## Monetization Options

1. **Free with Ads** (AdMob integration)
2. **Freemium** (free base, premium features)
3. **Subscription** (monthly wellness plans)
4. **One-time Purchase**

## Security & Privacy

- All data stored locally on device
- No data sent to servers by default
- Optional cloud backup feature
- GDPR compliant (no tracking)
- Optional notification permissions

## Troubleshooting

### App won't install:
- Ensure minimum Android 5.0 (API 21)
- Check device storage space
- Clear cache and try again

### Data not persisting:
- Check browser settings for storage permissions
- Ensure cookies/storage not blocked
- Try clearing app data and reinstalling

### Service worker not caching:
- Check browser console for errors
- Verify HTTPS is being used
- Clear service worker cache manually

## Future Enhancements

- [ ] Cloud backup and sync
- [ ] Notifications and reminders
- [ ] Social sharing features
- [ ] AI-powered mood insights
- [ ] Professional help resources
- [ ] Meditation audio library
- [ ] Multi-language support
- [ ] Wearable device integration

## Support & Resources

### Mental Health Hotlines:
- **US**: National Suicide Prevention Lifeline: 1-800-273-8255
- **US**: Crisis Text Line: Text HOME to 741741
- **International**: findahelpline.com

### Documentation:
- [PWA Documentation](https://web.dev/progressive-web-apps/)
- [Capacitor Documentation](https://capacitorjs.com/)
- [Android Development](https://developer.android.com/)

## License

This app is provided for educational and mental health support purposes. Feel free to modify and distribute according to your needs.

## Disclaimer

This app is designed as a supplementary mental health tool and should not replace professional medical advice. If you are experiencing a mental health crisis, please reach out to a mental health professional or crisis hotline immediately.

---

**Created with ❤️ for mental health awareness**

Version: 1.0.0  
Last Updated: December 28, 2025
