# 🏨 StayHub – Hotel Management System

A full-stack Hotel Management and Room Booking platform built using **React.js, Node.js, Express.js, and PostgreSQL**.

StayHub is a multi-hotel management platform that allows customers to explore hotels, view available rooms, and make bookings. Hotel administrators and receptionists can manage hotel operations, rooms, and customer bookings through role-based dashboards.

## 🚀 Live Demo

🔗 **Live Application:** [GO_TO_WEBSITE](https://stayhub-72i4.onrender.com/)

## 📸 Screenshots

### 🏠 Home Page

![Home Page](screenshots/home.png)

### 🔐 Login

![Login Page](./screenshots/login.png)

### 🏨 Hotels

![Hotels Page](./screenshots/hotels.png)

### 🛏️ Room Details

![Room Details](./screenshots/room-details.png)

### 📊 Admin Dashboard

![Admin Dashboard](./screenshots/admin-dashboard.png)

## ✨ Features

### 👤 Customer Features
- 🔐 User Registration and Login
- 🔑 Secure password hashing using bcrypt
- 🏨 Explore multiple hotels
- 🛏️ View available rooms
- 🖼️ View multiple images of rooms
- 📅 Book hotel rooms
- 📋 View booking details
- 🧾 Generate booking invoices
- 💳 Online payment integration
- 📱 Responsive user interface

### 👨‍💼 Hotel Admin Features
- 📊 Hotel-specific dashboard
- 🏨 Manage hotel information
- 🛏️ Add, update and delete rooms
- 🖼️ Upload hotel and room images
- 📅 Manage customer bookings
- 👥 Manage hotel staff
- 📈 Monitor hotel operations

### 🧑‍💼 Receptionist Features
- 📋 View hotel bookings
- 🛎️ Manage guest reservations
- 🏨 Access assigned hotel operations

### 🔒 Security Features
- JWT-based authentication
- bcrypt password hashing
- Role-based access control
- Hotel-specific data access
- Protected backend routes

## 🛠️ Technologies Used

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3

### Backend
- Node.js
- Express.js
- REST APIs

### Database
- PostgreSQL

### Authentication & Security
- JSON Web Token (JWT)
- bcrypt

### Image Upload
- Multer
- Cloudinary

### Additional Libraries
- PDFKit

### Deployment
- Render
- PostgreSQL

## 🏨 Sample Hotels

StayHub supports multiple hotels on a single platform.

1. Grand Palace Hotel
2. Ocean View Resort
3. Mountain Retreat

Each hotel has its own administrator, rooms, bookings, and receptionist access.

## 👥 User Roles

| Role | Permissions |
|---|---|
| Customer | Explore hotels and book rooms |
| Hotel Admin | Manage assigned hotel and operations |
| Receptionist | Manage assigned hotel reservations |

### Bookings
Stores customer reservations and their associated hotel and room information.

### Payments
Stores payment-related information for bookings.

## 🔐 Authentication & Authorization

StayHub uses JWT for authentication and bcrypt for password hashing.

The application supports three user roles:

- `customer`
- `hotel_admin`
- `receptionist`

Role-based middleware ensures that users can access only the operations permitted for their role.

Hotel administrators and receptionists are associated with specific hotels through `hotel_id`.

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Nithin1307/StayHub.git
```

### 2. Navigate to the Project

```bash
cd StayHub
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend folder.

```env
PORT=5000
DATABASE_URL=YOUR_DATABASE_URL
JWT_SECRET=YOUR_JWT_SECRET
```

Add any additional environment variables required by your image storage and payment configuration.

### 5. Start the Backend

```bash
npm start
```

### 6. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### 7. Start the Frontend

```bash
npm run dev
```

Open the frontend using the local URL displayed in your terminal.

## 🔮 Future Improvements

- ⭐ Hotel and room ratings
- 🔎 Advanced hotel search and filters
- 📍 Location-based hotel discovery
- 📧 Booking confirmation emails
- 📊 Advanced analytics dashboard
- 🎟️ Discount coupons and offers
- 📱 Improved mobile experience

---

Built as a full-stack development project to demonstrate React.js, Node.js, Express.js, PostgreSQL, authentication, role-based authorization, database management, and real-world hotel booking workflows.