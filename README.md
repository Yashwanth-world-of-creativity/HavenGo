# 🏡 HavenGo — Full-Stack Room Hosting & Booking Platform

> **Find Comfort. Book Instantly.**

HavenGo is a full-stack accommodation booking platform inspired by Airbnb that enables users to discover, host, review, and book properties through a secure and scalable web application.

Built using **Node.js, Express.js, MongoDB, Passport.js, Cloudinary, Mapbox, and EJS**, the platform implements real-world booking workflows, secure authentication, persistent sessions, cloud image management, location services, and MVC architecture.

---

## 🚀 Features

- 🔐 User Authentication & Authorization
- 🏠 Property Hosting & Management
- 📅 Room Booking System
- ⭐ Reviews & Ratings
- 🔍 Search & Filtering
- 🌍 Mapbox Location Integration
- ☁️ Cloudinary Image Uploads
- 🍪 Persistent Session Management
- 📱 Fully Responsive UI
- 🛡️ Protected Routes & Middleware

---

## 🛠️ Tech Stack

### Frontend
- HTML
- CSS
- JavaScript
- Bootstrap
- EJS

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose

### Authentication & Security
- Passport.js
- passport-local
- passport-local-mongoose
- express-session
- connect-mongo

### Cloud Services
- Cloudinary
- Multer
- multer-storage-cloudinary

### Maps & Location
- Mapbox
- Mapbox Geocoder API

### Deployment
- Render / Railway
- MongoDB Atlas

---

## 🏗️ MVC Architecture

HavenGo follows the MVC (Model-View-Controller) architecture for better scalability and maintainability.

```plaintext
Client (Browser)
        ↓
      Routes
        ↓
   Controllers
        ↓
      Models
        ↓
     MongoDB
        ↓
   Views (EJS)
        ↓
     Response
```

---

## 📂 Folder Structure

```plaintext
HavenGo/
│
├── controllers/
│   ├── listings.js
│   ├── reviews.js
│   ├── users.js
│   └── profile.js
│
├── models/
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── routes/
│   ├── listings.js
│   ├── reviews.js
│   └── users.js
│
├── views/
│   ├── listings/
│   ├── users/
│   ├── layouts/
│   └── includes/
│
├── public/
│   ├── css/
│   ├── js/
│   └── images/
│
├── middleware/
├── utils/
├── cloudConfig.js
├── app.js
├── package.json
└── .env
```

---

## 🔐 Authentication Flow

The application uses Passport.js with session-based authentication.

```plaintext
User Login
      ↓
Passport Authentication
      ↓
Session Created
      ↓
Session Stored in MongoDB
      ↓
Cookie Sent to Browser
      ↓
User Remains Authenticated
```

### Authentication Features

- User Registration
- User Login
- User Logout
- Password Hashing
- Session Authentication
- Protected Routes
- Persistent Login Sessions

---

## 🍪 Session Management

HavenGo uses:

- express-session
- connect-mongo

Sessions are stored inside MongoDB, making authentication persistent and production-ready.

### Benefits

- Persistent Login Sessions
- Survives Server Restarts
- Secure Authentication State
- Scalable Session Storage

---

## ☁️ Cloudinary Image Storage

Instead of storing images on the server, HavenGo stores images in Cloudinary.

### Upload Workflow

```plaintext
User Uploads Image
        ↓
Multer Middleware
        ↓
Cloudinary Upload
        ↓
Cloudinary Returns URL
        ↓
MongoDB Stores URL
        ↓
Image Rendered via CDN
```

### Benefits

- Faster Image Delivery
- Reduced Server Storage
- Global CDN Support
- Image Optimization
- Production Ready

---

## 🌍 Mapbox Integration

Mapbox is used for displaying listing locations and geocoding addresses.

### Features

- Interactive Maps
- Property Location Display
- Geocoding
- Coordinate-Based Listings
- Location Search

### Workflow

```plaintext
User Enters Location
          ↓
Mapbox Geocoder
          ↓
Coordinates Generated
          ↓
Stored in MongoDB
          ↓
Displayed on Map
```

---

## ⭐ Reviews & Ratings

Users can:

- Add Reviews
- Add Ratings
- Delete Reviews
- Share Feedback

### Review Information

- Rating
- Comment
- Author

---

## 🔍 Search & Filtering

Users can search and filter listings based on:

- Location
- Category
- Price
- Amenities
- Property Type

---

## 🗄️ Database Models

### User

```js
{
  username,
  email,
  password
}
```

### Listing

```js
{
  title,
  description,
  price,
  location,
  country,
  image,
  geometry,
  owner,
  reviews
}
```

### Review

```js
{
  rating,
  comment,
  author
}
```

---

## 🔗 Database Relationships

```plaintext
User
 ↓
Many Listings

Listing
 ↓
Many Reviews

Review
 ↓
One Author
```

---

## 🛡️ Security Features

- Password Hashing
- Passport Authentication
- Session Validation
- Authorization Middleware
- Route Protection
- Input Validation
- Error Handling Middleware

### Custom Middleware

```js
isLoggedIn
isOwner
validateListing
validateReview
```

---

## 📦 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/havengo.git
```

### Navigate to Project

```bash
cd havengo
```

### Install Dependencies

```bash
npm install
```

### Start Server

```bash
npm start
```

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory:

```env
ATLASDB_URL=
SECRET=
CLOUD_NAME=
CLOUD_API_KEY=
CLOUD_API_SECRET=
MAP_TOKEN=
```

---

## 🌐 Deployment

### Backend Hosting
- Render
- Railway

### Database
- MongoDB Atlas

### Image Storage
- Cloudinary

---

## 🎯 Learning Outcomes

This project helped in understanding:

- Full Stack Development
- MVC Architecture
- REST APIs
- Authentication & Authorization
- Session Management
- MongoDB Relationships
- Cloud Storage Integration
- Map Integration
- CRUD Operations
- Middleware
- Deployment Strategies

---

## 📄 Resume Description

Developed **HavenGo**, a full-stack room hosting and booking platform inspired by Airbnb, featuring secure authentication using Passport.js, persistent session management with connect-mongo, cloud image storage using Cloudinary, interactive location services with Mapbox, property listing management, reviews & ratings, and responsive UI using Node.js, Express.js, MongoDB, and EJS.

---

## 🏆 Key Highlights

- ✅ MVC Architecture
- ✅ Passport Authentication
- ✅ Session-Based Login System
- ✅ MongoDB Atlas Integration
- ✅ Cloudinary Image Storage
- ✅ Mapbox Integration
- ✅ Reviews & Ratings System
- ✅ Search & Filtering
- ✅ Protected Routes
- ✅ Production-Ready Backend Design

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

## 📜 License

This project is created for educational and learning purposes.
