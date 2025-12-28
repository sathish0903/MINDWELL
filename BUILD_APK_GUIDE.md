# 🏗️ Building APK - Step-by-Step Commands

## Prerequisites Check

```powershell
# Check if Java is installed
java -version

# Check if Node.js is installed
node --version
npm --version

# Check if Android Studio is installed
# (Look for it in your Applications)
```

If any are missing, install them first.

---

## Step 1: Install Capacitor

```powershell
# Install Capacitor CLI globally
npm install -g @capacitor/cli

# Navigate to your website folder
cd "C:\Users\sathish\OneDrive\Desktop\website"

# Initialize Capacitor (if not already done)
npx cap init

# When prompted, enter:
# App name: MindWell
# App ID: com.mindwell.app
# Directory: . (current directory)
```

---

## Step 2: Add Android Platform

```powershell
# From your website directory
cd "C:\Users\sathish\OneDrive\Desktop\website"

# Add Android
npx cap add android
```

**Result**: Creates `android/` folder with Android project

---

## Step 3: Copy Web Assets

```powershell
# From your website directory
npx cap copy android
```

**This copies your HTML, CSS, JS to the Android app**

---

## Step 4: Create Keystore (Security Certificate)

```powershell
# From your website directory
cd "C:\Users\sathish\OneDrive\Desktop\website"

# Create keystore (this will prompt you for details)
keytool -genkey -v -keystore MindWell.keystore `
  -keyalg RSA `
  -keysize 2048 `
  -validity 10000 `
  -alias MindWell

# When prompted:
# Enter keystore password: (create strong password)
# Re-enter password: (repeat)
# First and last name: Your Name
# Organizational unit: MindWell
# Organization: Your Company Name
# City or Locality: Your City
# State or Province: Your State
# Country Code: US (or your country)
# 
# Answer "yes" when asked to confirm

# Store this password somewhere safe!
```

**⚠️ SAVE THIS INFORMATION:**
- Keystore password: _______________
- Alias: MindWell
- Validity: 10000 days

---

## Step 5: Update build.gradle (Signing Config)

Open: `android/app/build.gradle`

Find the section with:
```gradle
buildTypes {
    release {
```

Add signing configuration:

```gradle
android {
    // ... other config ...
    
    signingConfigs {
        release {
            keyAlias 'MindWell'
            keyPassword 'YOUR_KEY_PASSWORD_HERE'
            storeFile file('MindWell.keystore')
            storePassword 'YOUR_STORE_PASSWORD_HERE'
        }
    }
    
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

Replace:
- `YOUR_KEY_PASSWORD_HERE` with your password
- `YOUR_STORE_PASSWORD_HERE` with your password

---

## Step 6: Open in Android Studio

```powershell
# From your website directory
npx cap open android
```

**This opens Android Studio with your Android project**

---

## Step 7: Build Signed APK in Android Studio

### Option A: Using Android Studio UI (Easiest)

1. In Android Studio, click **Build** menu
2. Select **Generate Signed APK** (or **Build Bundle**)
3. Select **APK** (not Bundle for first upload)
4. Click **Next**
5. **Select Key store path**: Click browse, find `MindWell.keystore`
6. **Key store password**: Enter your keystore password
7. **Key alias**: MindWell (should auto-fill)
8. **Key password**: Enter your key password
9. Click **Next**
10. **Destination folder**: Choose where to save (e.g., Desktop)
11. **Build Type**: Select **release**
12. Click **Finish**

**Wait 5-15 minutes...**

**Result**: `app-release.apk` or `app-release-universal.apk`

### Option B: Command Line

```powershell
# Navigate to android folder
cd "C:\Users\sathish\OneDrive\Desktop\website\android"

# Build release APK
./gradlew assembleRelease

# Or build App Bundle (preferred for Play Store)
./gradlew bundleRelease
```

**Result**: 
- APK: `app/build/outputs/apk/release/app-release.apk`
- Bundle: `app/build/outputs/bundle/release/app-release.aab`

---

## Step 8: Verify APK is Signed

```powershell
# Navigate to where your APK is
cd "C:\Users\sathish\OneDrive\Desktop"

# Verify signing
jarsigner -verify app-release.apk

# Should output: jar verified.
```

---

## Step 9: Upload to Play Store

The APK/AAB is ready!

1. Go to **https://play.google.com/console**
2. Click your app
3. Go to **Release** → **Production**
4. Click **Create New Release**
5. Upload your APK or AAB file
6. Click **Review Release**
7. Click **Start Rollout to Production**
8. Wait for Google review (2-4 hours)

---

## Troubleshooting

### Error: "keytool command not found"
- Java (JDK) not installed
- Install Java Development Kit from oracle.com

### Error: "Capacitor not found"
```powershell
# Install Capacitor globally
npm install -g @capacitor/cli

# Try again
npx cap init
```

### Error: "gradle command not found"
- Use Android Studio's UI instead
- Or ensure you have Gradle installed

### APK is too large (> 150MB)
- Normal for first build
- Play Store can handle it
- Can use App Bundle to reduce size

### "Unsigned APK"
- Use Android Studio's "Generate Signed APK"
- Don't build with command line first time
- Make sure to select your keystore

---

## File Locations After Building

**Keystore** (KEEP SAFE):
```
C:\Users\sathish\OneDrive\Desktop\website\MindWell.keystore
```

**APK File** (Upload to Play Store):
```
C:\Users\sathish\OneDrive\Desktop\website\android\app\build\outputs\apk\release\app-release.apk
```

**Bundle File** (Recommended for Play Store):
```
C:\Users\sathish\OneDrive\Desktop\website\android\app\build\outputs\bundle\release\app-release.aab
```

---

## Next Steps

1. ✅ Follow steps 1-7 above
2. ✅ Get `app-release.apk` or `app-release.aab`
3. ✅ Go to **play.google.com/console**
4. ✅ Upload APK/AAB
5. ✅ Wait for approval
6. ✅ App goes live!

---

**Version**: 1.0  
**Date**: December 2025  
**Status**: Ready to build ✅
