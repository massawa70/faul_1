# Deployment Guide - Fuel Station Management System

## 🚀 Production Deployment

### Backend Deployment (Node.js)

#### Option 1: Heroku

1. **Install Heroku CLI:**
```bash
npm install -g heroku
```

2. **Login and create app:**
```bash
cd backend
heroku login
heroku create fuel-station-sudan
```

3. **Set environment variables:**
```bash
heroku config:set MONGODB_URI="your-mongodb-uri"
heroku config:set JWT_SECRET="your-secret-key"
heroku config:set NODE_ENV="production"
```

4. **Deploy:**
```bash
git init
git add .
git commit -m "Initial deployment"
heroku git:remote -a fuel-station-sudan
git push heroku main
```

#### Option 2: DigitalOcean / VPS

1. **SSH into server:**
```bash
ssh root@your-server-ip
```

2. **Install Node.js:**
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

3. **Install PM2:**
```bash
npm install -g pm2
```

4. **Clone and setup:**
```bash
git clone your-repo
cd backend
npm install
```

5. **Create .env file:**
```bash
nano .env
# Add your environment variables
```

6. **Start with PM2:**
```bash
pm2 start src/index.js --name fuel-api
pm2 startup
pm2 save
```

7. **Setup Nginx reverse proxy:**
```bash
sudo apt-get install nginx
```

Create Nginx config: `/etc/nginx/sites-available/fuel-api`
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable site:
```bash
sudo ln -s /etc/nginx/sites-available/fuel-api /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

### MongoDB Atlas Setup

1. **Create Atlas Account:**
   - Go to https://www.mongodb.com/cloud/atlas
   - Sign up for free tier

2. **Create Cluster:**
   - Choose region closest to Sudan (Middle East or Europe)
   - Select M0 (Free tier) or higher

3. **Configure Network Access:**
   - Go to Network Access
   - Add IP: `0.0.0.0/0` (Allow from anywhere)
   - Or add specific server IPs

4. **Create Database User:**
   - Go to Database Access
   - Add new user with password
   - Grant readWrite privileges

5. **Get Connection String:**
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy connection string
   - Replace `<password>` and `<dbname>`

---

### Flutter App Deployment

#### Android APK Build

1. **Update app version:**
Edit `pubspec.yaml`:
```yaml
version: 1.0.0+1
```

2. **Update API URL:**
Edit `lib/core/constants/app_constants.dart`:
```dart
static const String baseUrl = 'https://your-production-api.com/api';
```

3. **Build release APK:**
```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`

4. **Build App Bundle (for Play Store):**
```bash
flutter build appbundle --release
```

Output: `build/app/outputs/bundle/release/app-release.aab`

#### iOS Build

1. **Update app in Xcode:**
```bash
open ios/Runner.xcworkspace
```

2. **Configure signing:**
   - Select Runner in project navigator
   - Go to Signing & Capabilities
   - Add your Apple Developer account
   - Select Team

3. **Build archive:**
```bash
flutter build ios --release
```

4. **Upload to App Store:**
   - Open Xcode
   - Product > Archive
   - Upload to App Store Connect

---

### Android Permissions Configuration

Update `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.fuelstation.sudan">
    
    <!-- Required Permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.CAMERA" />
    
    <application
        android:label="Fuel Station"
        android:icon="@mipmap/ic_launcher"
        android:usesCleartextTraffic="true">
        <!-- Rest of configuration -->
    </application>
</manifest>
```

---

### iOS Permissions Configuration

Update `ios/Runner/Info.plist`:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>We need your location to find nearby fuel stations</string>
<key>NSLocationAlwaysUsageDescription</key>
<string>We need your location to find nearby fuel stations</string>
<key>NSCameraUsageDescription</key>
<string>We need camera access to scan QR codes</string>
```

---

## 🔒 Security Checklist

### Backend
- [ ] Change JWT_SECRET to strong random string
- [ ] Enable MongoDB authentication
- [ ] Configure MongoDB IP whitelist
- [ ] Use HTTPS in production
- [ ] Enable rate limiting
- [ ] Set secure CORS origins
- [ ] Use helmet.js for security headers
- [ ] Enable MongoDB audit logs
- [ ] Regular security updates

### Flutter App
- [ ] Store sensitive data encrypted
- [ ] Use secure HTTPS endpoints
- [ ] Validate all user inputs
- [ ] Implement certificate pinning
- [ ] Obfuscate code in release builds
- [ ] Remove debug logs in production

---

## 📊 Monitoring & Logs

### Backend Monitoring

1. **PM2 Monitoring:**
```bash
pm2 monit
pm2 logs fuel-api
```

2. **Setup Log Rotation:**
```bash
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
```

### MongoDB Monitoring
- Use MongoDB Atlas built-in monitoring
- Set up alerts for high CPU/memory usage
- Monitor slow queries

---

## 🔄 CI/CD Pipeline (Optional)

### GitHub Actions Example

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy API

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: |
          cd backend
          npm install
      
      - name: Deploy to Heroku
        uses: akhileshns/heroku-deploy@v3.12.12
        with:
          heroku_api_key: ${{secrets.HEROKU_API_KEY}}
          heroku_app_name: "fuel-station-sudan"
          heroku_email: "your-email@example.com"
```

---

## 📱 App Store Requirements

### Google Play Store
1. Create keystore for signing
2. Privacy policy URL
3. App icon (512x512)
4. Screenshots (phone & tablet)
5. Feature graphic (1024x500)
6. Short & full description
7. Age rating questionnaire

### Apple App Store
1. Apple Developer account ($99/year)
2. App icons (multiple sizes)
3. Screenshots (all device sizes)
4. Privacy policy
5. App description
6. Keywords
7. Support URL

---

## 🌍 Scaling for All Sudan

### Database Scaling
- Use MongoDB sharding for large datasets
- Add read replicas for better performance
- Enable compression
- Create proper indexes

### API Scaling
- Use load balancer (Nginx/HAProxy)
- Deploy multiple API instances
- Implement caching (Redis)
- Use CDN for static assets

### App Optimization
- Implement pagination
- Use image compression
- Lazy load data
- Cache API responses
- Background sync for offline data

---

## 📞 Production Support

### Health Checks
- Monitor `/health` endpoint
- Set up uptime monitoring (UptimeRobot, Pingdom)
- Configure alerts for downtime

### Backup Strategy
- MongoDB Atlas automatic backups
- Export data regularly
- Test restore procedures

---

## 🎯 Launch Checklist

- [ ] Backend deployed and running
- [ ] MongoDB Atlas configured
- [ ] SSL certificate installed
- [ ] Domain name configured
- [ ] API tested on production
- [ ] Flutter app built for release
- [ ] App tested on real devices
- [ ] Privacy policy created
- [ ] Terms of service created
- [ ] Support contact configured
- [ ] Analytics integrated (optional)
- [ ] Crash reporting setup (optional)
- [ ] Monitoring configured
- [ ] Backup verified

---

Good luck with your deployment! 🚀

المجد للسودان 🇸🇩
