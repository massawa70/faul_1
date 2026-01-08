# API Testing Guide

Test your backend API using these sample requests. You can use **Postman**, **Thunder Client** (VS Code), **curl**, or any REST client.

---

## Base URL
```
http://localhost:3000/api
```

---

## 1. Authentication Endpoints

### Register New User
```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "Test User",
  "phone": "+249999999999",
  "password": "test123",
  "role": "user"
}
```

**Expected Response (201):**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR...",
  "user": {
    "_id": "...",
    "name": "Test User",
    "phone": "+249999999999",
    "role": "user",
    "createdAt": "2026-01-05T..."
  }
}
```

---

### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "phone": "+249333333333",
  "password": "user123"
}
```

**Expected Response (200):**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR...",
  "user": {
    "_id": "...",
    "name": "Ahmed Hassan",
    "phone": "+249333333333",
    "role": "user"
  }
}
```

**Save the token for authenticated requests!**

---

### Get Current User
```http
GET /api/auth/me
Authorization: Bearer YOUR_TOKEN_HERE
```

---

## 2. Station Endpoints

### Get All Stations
```http
GET /api/stations
```

**Expected Response (200):**
```json
[
  {
    "_id": "...",
    "name": "محطة النيل الأزرق / Blue Nile Station",
    "location": {
      "type": "Point",
      "coordinates": [32.5599, 15.5007]
    },
    "fuelTypes": [
      {
        "type": "petrol",
        "price": 650,
        "available": true,
        "quantity": 5000
      },
      {
        "type": "diesel",
        "price": 580,
        "available": true,
        "quantity": 3000
      }
    ],
    "address": "شارع النيل، الخرطوم",
    "phone": "+249912345678"
  }
]
```

---

### Get Nearby Stations
```http
GET /api/stations/nearby?lat=15.5007&lng=32.5599&maxDistance=10000
```

Parameters:
- `lat`: Latitude (required)
- `lng`: Longitude (required)
- `maxDistance`: Max distance in meters (optional, default: 10000)

---

### Get Station by ID
```http
GET /api/stations/{station_id}
```

---

### Create New Station (Protected - Owner/Admin only)
```http
POST /api/stations
Authorization: Bearer YOUR_TOKEN_HERE
Content-Type: application/json

{
  "name": "New Test Station",
  "location": {
    "type": "Point",
    "coordinates": [32.5000, 15.5000]
  },
  "fuelTypes": [
    {
      "type": "petrol",
      "price": 650,
      "available": true,
      "quantity": 5000
    },
    {
      "type": "diesel",
      "price": 580,
      "available": false,
      "quantity": 0
    }
  ],
  "address": "Test Address, Khartoum",
  "phone": "+249911111111"
}
```

---

### Update Station (Protected)
```http
PUT /api/stations/{station_id}
Authorization: Bearer YOUR_TOKEN_HERE
Content-Type: application/json

{
  "fuelTypes": [
    {
      "type": "petrol",
      "price": 670,
      "available": true,
      "quantity": 4000
    },
    {
      "type": "diesel",
      "price": 600,
      "available": true,
      "quantity": 2000
    }
  ]
}
```

---

### Delete Station (Protected)
```http
DELETE /api/stations/{station_id}
Authorization: Bearer YOUR_TOKEN_HERE
```

---

## 3. Fuel Request Endpoints

### Create Fuel Request
```http
POST /api/fuel-requests
Authorization: Bearer YOUR_TOKEN_HERE
Content-Type: application/json

{
  "stationId": "STATION_ID_HERE",
  "fuelType": "petrol",
  "quantity": 40,
  "totalPrice": 26000
}
```

**Expected Response (201):**
```json
{
  "_id": "...",
  "userId": "...",
  "stationId": "...",
  "fuelType": "petrol",
  "quantity": 40,
  "status": "pending",
  "totalPrice": 26000,
  "qrCode": "...",
  "createdAt": "2026-01-05T...",
  "updatedAt": "2026-01-05T..."
}
```

---

### Get My Fuel Requests
```http
GET /api/fuel-requests/my-requests
Authorization: Bearer YOUR_TOKEN_HERE
```

---

### Get All Fuel Requests (Owner/Admin only)
```http
GET /api/fuel-requests
Authorization: Bearer YOUR_TOKEN_HERE
```

---

### Get Fuel Request by ID
```http
GET /api/fuel-requests/{request_id}
Authorization: Bearer YOUR_TOKEN_HERE
```

---

### Update Request Status (Owner/Staff/Admin)
```http
PUT /api/fuel-requests/{request_id}
Authorization: Bearer YOUR_TOKEN_HERE
Content-Type: application/json

{
  "status": "approved"
}
```

Valid statuses: `pending`, `approved`, `completed`, `cancelled`

---

### Delete Fuel Request
```http
DELETE /api/fuel-requests/{request_id}
Authorization: Bearer YOUR_TOKEN_HERE
```

---

## 4. Testing Workflow

### Complete Test Flow:

1. **Register a new user**
   ```bash
   POST /api/auth/register
   ```

2. **Login and get token**
   ```bash
   POST /api/auth/login
   ```

3. **Get all stations**
   ```bash
   GET /api/stations
   ```

4. **Find nearby stations**
   ```bash
   GET /api/stations/nearby?lat=15.5&lng=32.5
   ```

5. **Create fuel request**
   ```bash
   POST /api/fuel-requests
   # Use a station ID from step 3
   ```

6. **View my requests**
   ```bash
   GET /api/fuel-requests/my-requests
   ```

7. **Update request status** (login as owner first)
   ```bash
   PUT /api/fuel-requests/{id}
   ```

---

## 5. cURL Examples

### Register:
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "phone": "+249999999999",
    "password": "test123",
    "role": "user"
  }'
```

### Login:
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "+249333333333",
    "password": "user123"
  }'
```

### Get Stations:
```bash
curl http://localhost:3000/api/stations
```

### Create Fuel Request:
```bash
curl -X POST http://localhost:3000/api/fuel-requests \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "stationId": "STATION_ID",
    "fuelType": "petrol",
    "quantity": 40,
    "totalPrice": 26000
  }'
```

---

## 6. Expected HTTP Status Codes

| Code | Meaning | Example |
|------|---------|---------|
| 200 | OK | Successful GET, PUT, or DELETE |
| 201 | Created | Successful POST (resource created) |
| 400 | Bad Request | Missing required fields |
| 401 | Unauthorized | Invalid or missing token |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 500 | Server Error | Server-side issue |

---

## 7. Common Error Responses

### Invalid Credentials:
```json
{
  "success": false,
  "message": "Invalid credentials"
}
```

### Missing Token:
```json
{
  "success": false,
  "message": "Not authorized to access this route"
}
```

### Validation Error:
```json
{
  "success": false,
  "message": "Please provide phone and password"
}
```

### Insufficient Permissions:
```json
{
  "success": false,
  "message": "User role 'user' is not authorized to access this route"
}
```

---

## 8. Postman Collection

Create a new Postman collection with these requests. Set up environment variables:
- `baseUrl`: `http://localhost:3000/api`
- `token`: (automatically set after login)

In login request, add this to "Tests" tab:
```javascript
if (pm.response.code === 200) {
    pm.environment.set("token", pm.response.json().token);
}
```

Then use `{{token}}` in Authorization headers.

---

## 9. Testing Checklist

- [ ] User registration works
- [ ] Login returns valid JWT token
- [ ] Token is saved and used in subsequent requests
- [ ] Cannot access protected routes without token
- [ ] Can view all stations
- [ ] Nearby stations query works with coordinates
- [ ] Can create fuel request
- [ ] Request appears in "my requests"
- [ ] Station owner can see requests for their stations
- [ ] Can update request status
- [ ] Admin can access all endpoints
- [ ] Regular user cannot create stations
- [ ] Geospatial queries return sorted results
- [ ] Invalid credentials are rejected

---

## 10. Database Verification

After running seed script, verify in MongoDB:

```javascript
// Connect to MongoDB (use MongoDB Compass or shell)

// Count users
db.users.countDocuments()  // Should be 4

// View stations
db.stations.find().pretty()

// Check fuel requests
db.fuelRequests.find().pretty()

// Test geospatial query
db.stations.find({
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [32.5599, 15.5007] },
      $maxDistance: 50000
    }
  }
})
```

---

## 11. Performance Testing

Test API performance:

**Load test with Apache Bench:**
```bash
ab -n 100 -c 10 http://localhost:3000/api/stations
```

**Expected results:**
- Response time: < 100ms for simple queries
- Throughput: > 100 requests/second
- No errors under normal load

---

## Troubleshooting

**Problem:** "Cannot connect to backend"
- Ensure backend is running: `npm run dev`
- Check correct port (default: 3000)
- Verify `localhost` vs `127.0.0.1`

**Problem:** "MongoDB connection failed"
- Check `.env` file has correct connection string
- Verify MongoDB Atlas IP whitelist
- Test internet connection

**Problem:** "401 Unauthorized"
- Ensure token is included in Authorization header
- Check token format: `Bearer YOUR_TOKEN`
- Token might be expired (re-login)

**Problem:** "403 Forbidden"
- User role doesn't have permission
- Try logging in with appropriate role (admin/owner)

---

**Happy Testing! 🧪**
