# TMS Backend

Backend API for TMS (Travel Management System) - Currently supporting contact form submissions and management.

## Features

- ✅ Contact form submission endpoint
- ✅ MongoDB integration for data persistence
- ✅ Input validation
- ✅ CORS support for frontend integration
- ✅ Status management for contacts
- ✅ Admin endpoints to view and manage submissions

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB (local or MongoDB Atlas)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/aroramohit213/TMS-backend.git
   cd TMS-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Update `.env` with your configuration:
   ```
   PORT=5000
   NODE_ENV=development
   MONGODB_URI=mongodb://localhost:27017/tms-db
   CORS_ORIGIN=http://localhost:3000
   ```

4. **Start MongoDB** (if using local)
   ```bash
   mongod
   ```

## Running the Server

### Development Mode
```bash
npm run dev
```
This uses `nodemon` for auto-reload on file changes.

### Production Mode
```bash
npm start
```

The server will start on `http://localhost:5000`

## API Endpoints

### Contact Form

#### Create Contact Submission
```http
POST /api/contacts
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "subject": "Travel Inquiry",
  "message": "I would like to inquire about your travel packages..."
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "Contact form submitted successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+1234567890",
    "subject": "Travel Inquiry",
    "message": "I would like to inquire about your travel packages...",
    "status": "new",
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-15T10:30:00Z"
  }
}
```

#### Get All Contacts (Admin)
```http
GET /api/contacts?status=new&page=1&limit=10
```

**Parameters:**
- `status` (optional): Filter by status (new, reviewed, responded, closed)
- `page` (optional): Page number (default: 1)
- `limit` (optional): Results per page (default: 10)

#### Get Contact by ID
```http
GET /api/contacts/:id
```

#### Update Contact
```http
PUT /api/contacts/:id
Content-Type: application/json

{
  "status": "reviewed",
  "notes": "Customer interested in summer packages"
}
```

#### Delete Contact
```http
DELETE /api/contacts/:id
```

#### Health Check
```http
GET /api/health
```

## Project Structure

```
TMS-backend/
├── config/
│   └── database.js          # MongoDB connection
├── controllers/
│   └── contactController.js # Contact form logic
├── models/
│   └── Contact.js           # Contact schema
├── routes/
│   └── contacts.js          # Contact endpoints
├── server.js                # Main application file
├── .env.example             # Environment template
├── .gitignore               # Git ignore file
├── package.json             # Dependencies
└── README.md                # This file
```

## Next Steps

1. **Connect Frontend**: Update the TMS frontend to send requests to `http://localhost:5000/api/contacts`
2. **Add Authentication**: Implement JWT or similar for admin endpoints
3. **Add Email Notifications**: Send confirmation emails to users
4. **Add Logging**: Implement structured logging
5. **Add Testing**: Write unit and integration tests
6. **Deploy**: Deploy to a cloud provider (Heroku, AWS, etc.)

## Database Schema

### Contact
```javascript
{
  name: String (required, 2-100 chars),
  email: String (required, valid email),
  phone: String (optional),
  subject: String (required, 3-200 chars),
  message: String (required, 10-5000 chars),
  status: String (new, reviewed, responded, closed),
  notes: String (optional),
  createdAt: Date,
  updatedAt: Date
}
```

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running: `mongod`
- Check MONGODB_URI in `.env`
- For MongoDB Atlas, ensure IP is whitelisted

### CORS Errors
- Update `CORS_ORIGIN` in `.env` to match your frontend URL
- Check browser console for specific CORS messages

### Port Already in Use
- Change `PORT` in `.env`
- Or kill the process: `lsof -i :5000` then `kill -9 <PID>`

## Contributing

1. Create a feature branch
2. Make your changes
3. Submit a pull request

## License

ISC

## Support

For issues or questions, please create a GitHub issue.
