# 🚢 Cruise Ship Management System

A comprehensive web-based application for managing cruise ship operations, allowing voyagers to book services and order items online, while providing staff with tools to manage bookings and orders efficiently.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [System Modules](#system-modules)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Firebase Configuration](#firebase-configuration)
- [Usage Guide](#usage-guide)
- [Testing](#testing)
- [Deployment](#deployment)
- [Code Standards](#code-standards)
- [Logging](#logging)
- [Optimization](#optimization)
- [Contributors](#contributors)

## 🎯 Project Overview

The Cruise Ship Management System revolutionizes how voyagers interact with cruise ship facilities. Traditional methods using walkie-talkies or telephones are replaced with an intuitive web application that allows passengers to:

- Order catering items (snacks, food, beverages)
- Order stationery items (gifts, chocolates, books)
- Book Resort-Movie tickets
- Schedule Beauty Salon appointments
- Reserve Fitness Center slots
- Book Party Halls for events

## ✨ Features

### For Voyagers
- **Secure Authentication**: Unique Voyager ID and password-based login
- **Catering Services**: Browse and order food, snacks, and beverages
- **Stationery Shopping**: Order gifts, chocolates, and books
- **Movie Bookings**: Select films and check seat availability
- **Beauty Salon**: Schedule beauty service appointments
- **Fitness Center**: Choose equipment and reserve workout slots
- **Party Hall Booking**: Select halls for various events (birthdays, weddings, etc.)
- **Order History**: Track all bookings and orders

### For Admin
- **User Management**: Register and manage voyagers
- **Item Management**: Add, edit, and delete items across all categories
- **Menu Maintenance**: Maintain catering and stationery menus
- **System Overview**: Dashboard with statistics

### For Manager
- **Booking Overview**: View all Resort-Movie ticket bookings
- **Service Monitoring**: Track beauty salon appointments
- **Fitness Tracking**: Monitor fitness center reservations
- **Event Management**: Oversee party hall bookings

### For Head Cook
- **Order Management**: View catering orders
- **Order Processing**: Update order status and delivery

### For Supervisor
- **Stationery Orders**: View and manage stationery orders
- **Delivery Coordination**: Issue delivery orders to departments

## 🏗️ System Modules

### 1. Voyager Module
- User registration with auto-generated Voyager ID
- Secure login with email and password
- Access to all booking and ordering services
- Order history and tracking

### 2. Admin Module
- Complete CRUD operations for all items
- Menu management across categories
- Voyager registration and management
- System analytics dashboard

### 3. Manager Module
- View all movie ticket bookings
- Monitor beauty salon appointments
- Track fitness center reservations
- Oversee party hall bookings

### 4. Head Cook Module
- View all catering orders
- Manage order fulfillment
- Update order status

### 5. Supervisor Module
- View all stationery orders
- Coordinate delivery to departments
- Update order status

## 💻 Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Firebase Realtime Database
- **Authentication**: Firebase Authentication
- **Storage**: Firebase Storage
- **Hosting**: Firebase Hosting (recommended)
- **Version Control**: Git & GitHub

## 📁 Project Structure

```
cruiseShipManagement/
├── index.html                 # Landing page
├── css/
│   └── style.css             # Global styles
├── js/
│   ├── firebase-config.js    # Firebase configuration
│   ├── logger.js             # Logging utility
│   ├── auth.js               # Authentication service
│   ├── utils.js              # Utility functions
│   ├── voyager-login.js      # Voyager login logic
│   ├── voyager-register.js   # Voyager registration
│   ├── voyager-dashboard.js  # Voyager dashboard
│   ├── admin-login.js        # Admin login
│   ├── admin-dashboard.js    # Admin dashboard
│   ├── manager-login.js      # Manager login
│   ├── manager-dashboard.js  # Manager dashboard
│   ├── headcook-login.js     # Head cook login
│   ├── headcook-dashboard.js # Head cook dashboard
│   ├── supervisor-login.js   # Supervisor login
│   └── supervisor-dashboard.js # Supervisor dashboard
├── voyager/
│   ├── login.html
│   ├── register.html
│   └── dashboard.html
├── admin/
│   ├── login.html
│   └── dashboard.html
├── manager/
│   ├── login.html
│   └── dashboard.html
├── headcook/
│   ├── login.html
│   └── dashboard.html
├── supervisor/
│   ├── login.html
│   └── dashboard.html
├── docs/
│   ├── FIREBASE_SETUP.md
│   ├── TEST_CASES.md
│   └── PROJECT_REPORT.md
├── firebase.json
├── database.rules.json
└── README.md
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- Firebase account
- Git

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/cruise-ship-management.git
   cd cruise-ship-management
   ```

2. **Install Firebase CLI**
   ```bash
   npm install -g firebase-tools
   ```

3. **Login to Firebase**
   ```bash
   firebase login
   ```

4. **Initialize Firebase**
   ```bash
   firebase init
   ```
   - Select: Hosting, Database, Authentication
   - Choose your Firebase project
   - Set public directory to current directory

5. **Configure Firebase**
   - Update `js/firebase-config.js` with your Firebase credentials
   - See [FIREBASE_SETUP.md](docs/FIREBASE_SETUP.md) for detailed instructions

6. **Setup Database Rules**
   - Copy contents from `database.rules.json`
   - Apply to Firebase Realtime Database

7. **Run locally**
   ```bash
   firebase serve
   ```
   - Open browser to `http://localhost:5000`

## 🔧 Firebase Configuration

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project or select existing one
3. Enable Authentication (Email/Password)
4. Create Realtime Database
5. Copy configuration and update `js/firebase-config.js`

See detailed setup instructions in [docs/FIREBASE_SETUP.md](docs/FIREBASE_SETUP.md)

## 📖 Usage Guide

### For Voyagers

1. **Registration**
   - Navigate to Voyager Registration
   - Fill in your details
   - Auto-generated Voyager ID will be assigned
   - Complete registration

2. **Login**
   - Use your email and password
   - Access your personalized dashboard

3. **Booking Services**
   - Navigate through different service categories
   - Select desired items/services
   - Confirm bookings
   - Track order status in "My Orders"

### For Staff (Admin, Manager, Head Cook, Supervisor)

1. **Login**
   - Use staff credentials provided by admin
   - Access role-specific dashboard

2. **Managing Operations**
   - View relevant orders/bookings
   - Update status as needed
   - Generate reports (Admin)

## 🧪 Testing

Comprehensive test cases are documented in [docs/TEST_CASES.md](docs/TEST_CASES.md)

### Running Tests

1. **Manual Testing**
   - Follow test cases in TEST_CASES.md
   - Verify each user flow
   - Check database operations

2. **Browser Compatibility**
   - Chrome (Recommended)
   - Firefox
   - Safari
   - Edge

## 🌐 Deployment

### Deploy to Firebase Hosting

```bash
firebase deploy
```

### Alternative Hosting Options

- **GitHub Pages**: For static hosting
- **Netlify**: Connect your repository
- **Vercel**: Import from GitHub

## 📝 Code Standards

### JavaScript
- ES6+ syntax
- Modular code structure
- Async/await for asynchronous operations
- Proper error handling
- JSDoc comments for functions

### HTML
- Semantic HTML5 elements
- Accessible markup (ARIA labels)
- SEO-friendly structure

### CSS
- CSS3 with custom properties
- Mobile-first responsive design
- BEM naming convention (recommended)

### Git Workflow
- Meaningful commit messages
- Feature branches
- Pull requests for major changes

## 📊 Logging

Every action in the system is logged using our custom logging utility:

- **User Actions**: Login, logout, registration
- **Database Operations**: Create, read, update, delete
- **Page Views**: Track navigation
- **Errors**: Capture and log exceptions
- **System Events**: Important state changes

Logs are stored in Firebase Realtime Database under `/logs` path.

### Log Levels
- `INFO`: General information
- `SUCCESS`: Successful operations
- `WARN`: Warning messages
- `ERROR`: Error messages

## ⚡ Optimization

### Code Level
- Minified JavaScript and CSS
- Lazy loading of images
- Debounced search inputs
- Efficient database queries

### Architecture Level
- Modular code structure
- Separation of concerns
- Service layer pattern
- Singleton pattern for services

### Database Optimization
- Indexed queries
- Denormalized data where appropriate
- Pagination for large datasets
- Cached frequent queries

### Performance
- Asset compression
- Browser caching
- CDN usage for Firebase
- Progressive Web App features (optional)

## 👥 Contributors

- Your Name - Initial Development
- [GitHub Profile](https://github.com/yourusername)

## 📄 License

This project is developed as part of an academic assignment. All rights reserved.

## 🤝 Support

For issues, questions, or contributions:
- Create an issue on GitHub
- Contact: your.email@example.com

## 📚 Additional Documentation

- [Firebase Setup Guide](docs/FIREBASE_SETUP.md)
- [Test Cases](docs/TEST_CASES.md)
- [Project Report](docs/PROJECT_REPORT.md)

---

**Note**: This is an educational project demonstrating web application development with Firebase integration, modular JavaScript, and role-based access control.

## 🎓 Learning Outcomes

- Firebase Authentication implementation
- Real-time database operations
- Role-based access control
- Responsive web design
- Modular JavaScript architecture
- Logging and error handling
- Git version control

---

**Project Status**: ✅ Active Development

**Last Updated**: January 2026
