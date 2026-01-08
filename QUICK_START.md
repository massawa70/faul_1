# ⚡ Quick Start Guide - Fuel Station Management System

This guide will help you get the application running in **15 minutes**.

---

## 📋 Prerequisites Checklist

Before starting, make sure  you have:
- [ ] Flutter SDK installed (run `flutter --version`)
- [ ] Node.js installed (run `node --version`)
- [ ] MongoDB Atlas account (free tier)
- [ ] Android Studio (for Android) or Xcode (for iOS)
- [ ] VS Code or Android Studio IDE

---

## 🚀 Quick Setup (3 Steps)

### Step 1: Backend Setup (5 minutes)

```bash
# Navigate to backend folder
cd backend

# Install dependencies
npm install

# Create .env file
copy .env.example .env    # Windows
# or
cp .env.example .env      # Mac/Linux

# Edit .env file with your MongoDB Atlas connection string
# Use Notepad, VS Code, or any text editor
```

**Configure MongoDB Atlas:**
1. Go to https://www.mongodb.com/cloud/atlas
2. Create free account
3. Create a new cluster (M0 Free)
4. Click "Connect" -> "Connect your application"
5. Copy connection string
6. Replace in `.env` file:
```env
MONGODB_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/fuel-station-db
JWT_SECRET=mysu persuasive_secret_key_123456789
PORT=3000
```

**Start the server:**
```bash
npm run dev
```

Server should start on `http://localhost:3000` ✅

---

### Step 2: Seed Database (2 minutes)

In a new terminal (keep previous one running):

```bash
cd backend
node seed.js
```

This creates:
- 4 test users (admin, 2 owners, 1 regular user)
- 4 fuel stations in Khartoum
- 2 sample fuel requests

**Test Credentials:**
- Admin: `+249123456789` / `admin123`
- Owner: `+249111111111` / `owner123`
- User: `+249333333333` / `user123`

---

### Step 3: Flutter App Setup (5 minutes)

In a new terminal:

```bash
# Navigate to project root
cd fuel_1

# Install dependencies
flutter pub get

# Check connected devices
flutter devices
```

**Update API URL:**

Edit `lib/core/constants/app_constants.dart`:

```dart
// For Android Emulator:
static const String baseUrl = 'http://10.0.2.2:3000/api';

// For iOS Simulator:
static const String baseUrl = 'http://localhost:3000/api';

// For Physical Device (replace with your computer's IP):
static const String baseUrl = 'http://192.168.1.X:3000/api';
```

**Find your computer's IP:**
- Windows: `ipconfig` (look for IPv4)
- Mac/Linux: `ifconfig` or `ip addr`

**Run the app:**
```bash
flutter run
```

---

## 🎯 Quick Test Flow

1. **Login** with: `+249333333333` / `user123`
2. **View Stations** - See 4 stations in Khartoum
3. **Select Station** - Tap on any station
4. **Request Fuel**:
   - Choose petrol or diesel
   - Select quantity (use slider)
   - Tap "Request Fuel"
5. **View QR Code** - Unique code appears
6. **Check Requests** - Go to "Requests" tab
7. **View History** - See all your requests

---

## 🛠️ Troubleshooting

### Cannot connect to backend

**Problem:** App shows "Connection error"

**Solutions:**
1. Make sure backend is running (`npm run dev`)
2. Check API URL in `app_constants.dart`
3. For Android emulator, use `10.0.2.2` not `localhost`
4. Disable firewall temporarily
5. Check backend logs for errors

### MongoDB connection failed

**Problem:** "Error connecting to MongoDB"

**Solutions:**
1. Verify connection string in `.env`
2. Check MongoDB Atlas IP whitelist (add `0.0.0.0/0`)
3. Verify database user credentials
4. Check internet connection

### Location permission denied

**Problem:** Cannot find nearby stations

**Solutions:**
1. Grant location permission in device settings
2. For emulator, set mock location
3. App will still show all stations

### Build errors

**Problem:** Flutter build fails

**Solutions:**
```bash
flutter clean
flutter pub get
flutter run
```

---

## 📱 Platform-Specific Notes

### Android

- Minimum SDK: 21 (Android 5.0)
- Target SDK: 34 (Android 14)
- Permissions are auto-requested

### iOS

- Minimum iOS: 12.0
- Requires Xcode 14+
- Location permission must be approved manually

---

##  Next Steps

After successfully running the app:

1. **Explore Features**:
   - Register new account
   - Create fuel requests
   - View QR codes
   - Check request history

2. **Test Different Roles**:
   - Login as station owner
   - Create your own station
   - Manage fuel availability

3. **Development**:
   - Modify UI themes
   - Add new features
   - Integrate payment systems

4. **Production**:
   - Deploy backend (see `DEPLOYMENT.md`)
   - Build release APK
   - Configure app signing
   - Submit to Play Store

---

## 📞 Need Help?

1. Check `README.md` for detailed documentation
2. Review `DEPLOYMENT.md` for production setup
3. Check backend logs: Backend terminal output
4. Check Flutter logs: `flutter logs`

---

## ✅ Success Checklist

- [ ] Backend running on port 3000
- [ ] Database seeded with test data
- [ ] Flutter app running on device/emulator
- [ ] Can login with test account
- [ ] Can view stations
- [ ] Can create fuel request
- [ ] QR code generated successfully

---

**Congratulations! 🎉**

You now have a fully functional fuel station management system running!

المجد للسودان 🇸🇩
