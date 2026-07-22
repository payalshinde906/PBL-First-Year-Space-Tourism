# Space Tourism Management System 🚀

## 📌 Project Overview
The **Space Tourism Management System** is developed as part of **Second Year Project Based Learning (PBL-I)** for Computer Engineering.  
This project focuses on managing space tourism operations such as destination selection, passenger details, booking simulation, and more using a modern web-based approach.

## ✨ Key Features
- **User Authentication**: Register and login with secure local storage persistence
- **Admin Dashboard**: View all bookings and user feedback
- **Advanced Booking System**:
  - Multiple destinations (Low Earth Orbit, Moon, Mars, Venus Flyby, Jupiter Orbit, Saturn Rings Tour)
  - Dynamic passenger count (1-10 tickets) with individual name/age validation
  - Fixed launch windows with capacity management (max 50 seats per window)
  - Real-time price calculation
- **Interactive Solar System Background**: 8 planets + Pluto, each with click-to-view info popups
- **Safety Instructions Modal**: Displayed after successful booking
- **Responsive Design**: Modern UI with glassmorphism and neon aesthetics
- **User Feedback System**: Submit and view feedback with star ratings

## 🛠 Technologies Used
- **HTML5**: Structure
- **CSS3**: Styling (animations, gradients, glassmorphism)
- **Vanilla JavaScript**: Frontend logic
- **Node.js**: Simple static file server
- **LocalStorage**: Data persistence for users, bookings, and feedback

## 🚀 Getting Started

### Prerequisites
- Node.js installed

### Installation & Running
1. Clone the repository
2. Navigate to the project directory
3. Start the server:
   ```bash
   node src/server.js
   ```
4. Open your browser and go to http://localhost:8000

### Credentials
- **Admin**:
  - Username: `admin`
  - Password: `admin123`

## 📂 Project Structure
```
PBL-First-Year-Space-Tourism/
├── src/
│   ├── index.html    # Main application file (HTML/CSS/JS)
│   └── server.js     # Node.js static file server
├── ppt/              # Project presentation
├── report/           # Project report
└── README.md
```

## 🎯 Detailed Features Breakdown

### 1. Solar System Background
- **9 Planets**: Mercury, Venus, Earth, Mars, Jupiter, Saturn (with rings), Uranus, Neptune, and Pluto (bonus dwarf planet)
- **Animations**: Slow floating and rotation for each planet
- **Info Popups**: Clicking any planet shows accurate facts about it
- **Visual Depth**: Planets are sized and positioned with depth in mind

### 2. Booking System
- **Destination Selection**: Choose from 6 space destinations
- **Ticket Count**: 1-10 passengers
- **Passenger Details**: Each passenger must provide name (min 2 chars) and age (min 18 years)
- **Date & Launch Window**: Select future travel date and one of four fixed launch windows
- **Capacity Checks**: Launch windows are disabled and marked as "Fully Booked" when capacity is reached (50 seats max)

### 3. Authentication
- **User Registration**: Create new user accounts
- **User Login**: Existing users can log in
- **Admin Login**: Special admin dashboard access
- **Session Management**: Persistent login state using localStorage

### 4. Admin Dashboard
- **All Bookings**: View every booking made with detailed passenger and pricing info
- **All Feedback**: View all user feedback with ratings

### 5. User Dashboard
- **Book Journey**: Access the booking form
- **My Bookings**: View your own booking history
- **Submit Feedback**: Provide feedback and a star rating

## 📜 Key Data Storage Keys (localStorage)
- `spaceUsers`: Array of registered users
- `spaceBookings`: Array of all bookings
- `spaceFeedbacks`: Array of all feedback submissions
- `currentUser`: Currently logged-in user session

## 👥 Team Members
- Ms. Payal Shinde  
- Mr. Krishna Saner  
- Ms. Manshi Kawade  
- Mr. Vedant Mane  

## 👩‍🏫 Guided By
- Prof. Dipali Khairnar  
Department of Computer Engineering  
D.Y. Patil University, Pune

## 🎓 Academic Details
- Project Type: Second Year PBL-I  
- Academic Year: 2022–2023  

## 📜 Copyright Notice
© 2024 Payal Shinde and team.  
This project is created for **educational purposes only**.  
All content, code, and documentation are protected under copyright.  
Reproduction or reuse without permission is strictly prohibited.
