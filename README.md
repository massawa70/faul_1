# Fuel Station Management System - Sudan

## نظام إدارة محطات الوقود - السودان

A comprehensive fuel station management application designed for Sudan, addressing local challenges such as fuel shortages, queue management, weak internet connectivity, and supporting both Arabic and English languages.

---

## 📱 Features

### Mobile App (Flutter)
- ✅ **User Authentication** - Phone-based login and registration
- ✅ **Station Discovery** - View nearby fuel stations with geolocation
- ✅ **Real-time Fuel Availability** - Check petrol and diesel availability
- ✅ **Fuel Requests** - Request fuel with quantity selection
- ✅ **QR Code Generation** - Each request generates a unique QR code
- ✅ **Request History** - Track all fuel requests and their status
- ✅ **Bilingual Support** - Arabic (RTL) and English
- ✅ **Offline Support** - Local caching for weak internet
- ✅ **Dark Mode** - Light and dark theme support

### Backend API (Node.js + Express)
- ✅ **RESTful API** - Clean, scalable architecture
- ✅ **JWT Authentication** - Secure token-based auth
- ✅ **Role-Based Access Control** - Admin, Station Owner, Staff, User
- ✅ **MongoDB Atlas** - Cloud database
- ✅ **Geospatial Queries** - Find nearby stations
- ✅ **Request Management** - Track fuel requests and status
- ✅ **Payment Tracking** - Cash, QR, and electronic payments

---

## 🛠️ Tech Stack

### Frontend (Mobile)
- **Framework:** Flutter 3.x
- **State Management:** BLoC Pattern
- **Storage:** Hive (offline cache) + SharedPreferences
- **HTTP Client:** http package
- **QR Codes:** qr_flutter, qr_code_scanner
- **Location:** geolocator, permission_handler

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB Atlas
- **Authentication:** JWT (jsonwebtoken)
- **Password Hashing:** bcryptjs
- **Validation:** express-validator

---

## 📂 Project Structure

```
fuel_1/
├── lib/                          # Flutter app
│   ├── core/
│   │   ├── config/              # API configuration
│   │   ├── constants/           # App constants
│   │   └── theme/               # App themes
│   ├── models/                  # Data models
│   ├── services/                # API services
│   ├── features/
│   │   ├── auth/                # Authentication
│   │   │   ├── bloc/
│   │   │   └── pages/
│   │   └── home/                # Main app screens
│   └── main.dart
│
├── backend/                      # Node.js API
│   ├── src/
│   │   ├── config/              # Database config
│   │   ├── models/              # Mongoose models
│   │   ├── controllers/         # Route controllers
│   │   ├── routes/              # API routes
│   │   ├── middleware/          # Auth middleware
│   │   └── index.js             # Server entry
│   ├── package.json
│   └── .env.example
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.x or higher)
- Node.js (16.x or higher)
- MongoDB Atlas account
- Android Studio / Xcode
- VS Code (recommended)

### Backend Setup

1. **Navigate to backend folder:**
```bash
cd backend
```

2. **Install dependencies:**
```bash
npm install
```

3. **Create environment file:**
```bash
cp .env.example .env
```

4. **Configure MongoDB Atlas:**
   - Create a MongoDB Atlas account at https://www.mongodb.com/cloud/atlas
   - Create a new cluster
   - Get your connection string
   - Update `.env` file with your MongoDB URI:
```env
MONGODB_URI=mongodb+srv://username:password@cluster.xxxxx.mongodb.net/fuel-station-db
JWT_SECRET=your-secret-key-here
```

5. **Start the server:**
```bash
# Development mode with auto-reload
npm run dev

# Production mode
npm start
```

Server will run on `http://localhost:3000`

### Flutter App Setup

1. **Navigate to project root:**
```bash
cd fuel_1
```

2. **Install dependencies:**
```bash
flutter pub get
```

3. **Update API URL:**
   - Open `lib/core/constants/app_constants.dart`
   - Update `baseUrl` to your backend URL:
```dart
static const String baseUrl = 'http://YOUR_IP:3000/api';
// For Android Emulator: http://10.0.2.2:3000/api
// For iOS Simulator: http://localhost:3000/api
// For Physical Device: http://YOUR_COMPUTER_IP:3000/api
```

4. **Run the app:**
```bash
# Check connected devices
flutter devices

# Run on connected device
flutter run

# Build APK for Android
flutter build apk --release
```

---

## 📊 Database Collections

### users
```javascript
{
  _id: ObjectId,
  name: String,
  phone: String (unique),
  password: String (hashed),
  role: String (enum: admin, station_owner, staff, user),
  createdAt: Date
}
```

### stations
```javascript
{
  _id: ObjectId,
  name: String,
  location: {
    type: "Point",
    coordinates: [longitude, latitude]
  },
  fuelTypes: [{
    type: String (petrol/diesel),
    price: Number,
    available: Boolean,
    quantity: Number
  }],
  ownerId: ObjectId (ref: User),
  address: String,
  phone: String,
  createdAt: Date
}
```

### fuel_requests
```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: User),
  stationId: ObjectId (ref: Station),
  fuelType: String (petrol/diesel),
  quantity: Number,
  status: String (pending/approved/completed/cancelled),
  totalPrice: Number,
  qrCode: String,
  createdAt: Date,
  updatedAt: Date
}
```

### payments
```javascript
{
  _id: ObjectId,
  requestId: ObjectId (ref: FuelRequest),
  method: String (cash/qr/electronic),
  status: String (pending/completed/failed),
  amount: Number,
  createdAt: Date
}
```

---

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Stations
- `GET /api/stations` - Get all stations
- `GET /api/stations/nearby?lat=X&lng=Y` - Get nearby stations
- `GET /api/stations/:id` - Get station by ID
- `POST /api/stations` - Create station (protected)
- `PUT /api/stations/:id` - Update station (protected)
- `DELETE /api/stations/:id` - Delete station (protected)

### Fuel Requests
- `POST /api/fuel-requests` - Create request (protected)
- `GET /api/fuel-requests` - Get all requests (admin/owner)
- `GET /api/fuel-requests/my-requests` - Get user's requests
- `GET /api/fuel-requests/:id` - Get request by ID
- `PUT /api/fuel-requests/:id` - Update request status
- `DELETE /api/fuel-requests/:id` - Delete request

---

## 👥 User Roles

| Role | Permissions |
|------|-------------|
| **User** | Request fuel, view stations, view own requests |
| **Station Owner** | Manage own stations, update fuel availability, manage requests |
| **Staff** | Update request status, manage assigned station |
| **Admin** | Full system access, manage all resources |

---

## 🌐 Offline Support

The app uses Hive for local caching:
- Station data is cached locally
- Last known fuel prices are stored
- Requests are queued when offline
- Auto-sync when connection is restored

---

## 🔒 Security Features

- ✅ Password hashing with bcrypt
- ✅ JWT token authentication
- ✅ Role-based access control
- ✅ Input validation
- ✅ Secure environment variables
- ✅ CORS protection
- ✅ MongoDB injection prevention

---

## 📱 Android Permissions

Add to `android/app/src/main/AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.CAMERA" />
```

---

## 🎨 Localization

The app supports:
- **Arabic (العربية)** - Default, RTL layout
- **English** - LTR layout

All UI text is bilingual, displayed as:
```
العربية / English
```

---

## 🚧 Future Enhancements

- [ ] Push notifications for fuel availability
- [ ] Electronic wallet integration
- [ ] Station analytics dashboard (web)
- [ ] QR code scanning for payment
- [ ] Multi-language support (add more languages)
- [ ] Fuel price history charts
- [ ] Station reviews and ratings
- [ ] Real-time queue monitoring
- [ ] SMS notifications
- [ ] Admin web dashboard

---

## 📝 License

This project is developed for fuel station management in Sudan.

---

## 👨‍💻 Development

### Testing API Endpoints

Use tools like Postman or curl:

```bash
# Register user
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Ahmed Ali",
    "phone": "+249123456789",
    "password": "password123",
    "role": "user"
  }'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "+249123456789",
    "password": "password123"
  }'
```

---

## 🐛 Troubleshooting

### Common Issues

**1. Cannot connect to backend from Android emulator:**
- Use `http://10.0.2.2:3000/api` instead of `localhost`

**2. Location permission denied:**
- Enable location in device settings
- Grant permission when prompted

**3. MongoDB connection error:**
- Check MongoDB Atlas IP whitelist
- Verify connection string in `.env`
- Ensure network connectivity

**4. Build errors:**
```bash
flutter clean
flutter pub get
flutter run
```

---

## 📞 Support

For issues and questions:
- Check existing documentation
- Review error logs
- Test API endpoints separately
- Verify environment variables

---

## 🌟 Credits

Built with ❤️ for fuel station management in Sudan.

**Technologies:**
- Flutter - Google
- Node.js - OpenJS Foundation
- MongoDB - MongoDB Inc.
- Express.js - Community

---

المجد للسودان 🇸🇩
Glory to Sudan
