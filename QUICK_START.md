# 🚀 Quick Start Guide - Cruise Ship Management System

## Get Started in 5 Minutes!

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/cruise-ship-management.git
cd cruise-ship-management
```

### Step 2: Setup Firebase

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project named "cruise-ship-management"
3. Enable **Email/Password** Authentication
4. Create a **Realtime Database** (start in test mode)
5. Copy your Firebase configuration

### Step 3: Update Configuration

Open `js/firebase-config.js` and replace with your Firebase config:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT.firebaseio.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

### Step 4: Run Locally

**Option 1: Using Firebase CLI (Recommended)**
```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize Firebase
firebase init

# Serve locally
firebase serve
```

**Option 2: Using Python HTTP Server**
```bash
python -m http.server 8000
```

**Option 3: Using Node.js HTTP Server**
```bash
npx http-server
```

Open your browser to `http://localhost:5000` (or 8000/8080)

### Step 5: Create Admin User

1. Register as a new user from the voyager registration page
2. Go to Firebase Console → Authentication
3. Copy the user's UID
4. Go to Realtime Database
5. Add/Update the user's role:

```json
{
  "users": {
    "USER_UID_HERE": {
      "role": "admin",
      "name": "Admin User",
      "email": "admin@cruise.com"
    }
  }
}
```

### Step 6: Add Sample Data (Optional)

Copy this data to your Firebase Realtime Database:

```json
{
  "catering": {
    "item1": {
      "name": "Grilled Salmon",
      "category": "Main Course",
      "price": 25.99,
      "description": "Fresh Atlantic salmon with herbs"
    },
    "item2": {
      "name": "Caesar Salad",
      "category": "Appetizer",
      "price": 12.99,
      "description": "Classic Caesar with parmesan"
    }
  },
  "stationery": {
    "item1": {
      "name": "Cruise Souvenir Set",
      "category": "Gift",
      "price": 35.99,
      "description": "Commemorative cruise items"
    }
  },
  "movies": {
    "movie1": {
      "title": "Ocean Adventure",
      "showtime": "7:00 PM",
      "price": 15.00,
      "availableSeats": 50,
      "viewType": "Ocean View"
    }
  },
  "salon": {
    "service1": {
      "name": "Hair Styling",
      "price": 45.00,
      "duration": "60 minutes",
      "description": "Professional hair styling"
    }
  },
  "fitness": {
    "slot1": {
      "name": "Morning Gym Session",
      "price": 20.00,
      "timeSlot": "6:00 AM - 8:00 AM",
      "equipment": "Full Access"
    }
  },
  "partyhalls": {
    "hall1": {
      "name": "Grand Ballroom",
      "price": 500.00,
      "capacity": 200,
      "description": "Perfect for weddings and large events"
    }
  }
}
```

### Step 7: Test the Application

1. **As Voyager**:
   - Register a new account
   - Login and explore services
   - Place test orders

2. **As Admin**:
   - Login with admin credentials
   - Add/Edit/Delete items
   - View voyagers list

3. **As Manager**:
   - Create manager account (update role in Firebase)
   - View all bookings

4. **As Head Cook**:
   - Create headcook account
   - View catering orders

5. **As Supervisor**:
   - Create supervisor account
   - View stationery orders

## 📋 Test Accounts Setup

Create these test accounts for full testing:

```json
{
  "users": {
    "admin_uid": {
      "email": "admin@cruise.com",
      "role": "admin",
      "name": "Admin User"
    },
    "manager_uid": {
      "email": "manager@cruise.com",
      "role": "manager",
      "name": "Manager User"
    },
    "cook_uid": {
      "email": "cook@cruise.com",
      "role": "headcook",
      "name": "Head Cook"
    },
    "supervisor_uid": {
      "email": "supervisor@cruise.com",
      "role": "supervisor",
      "name": "Supervisor User"
    }
  }
}
```

## 🚀 Deploy to Firebase Hosting

```bash
# Build (if you have a build process)
npm run build

# Deploy to Firebase
firebase deploy
```

Your app will be live at: `https://YOUR_PROJECT.web.app`

## 🔧 Troubleshooting

### Issue: Firebase not initialized
**Solution**: Make sure you've replaced the config in `js/firebase-config.js`

### Issue: Login not working
**Solution**: 
- Check if Email/Password auth is enabled in Firebase Console
- Check browser console for errors

### Issue: Data not loading
**Solution**:
- Check Firebase Realtime Database rules
- Make sure you're logged in
- Check browser console for errors

### Issue: CORS errors
**Solution**: Use Firebase serve or a proper HTTP server, not file:// protocol

## 📚 Next Steps

1. ✅ Review [README.md](README.md) for complete documentation
2. ✅ Check [FIREBASE_SETUP.md](docs/FIREBASE_SETUP.md) for detailed Firebase setup
3. ✅ Run through [TEST_CASES.md](docs/TEST_CASES.md) to verify functionality
4. ✅ Read [PROJECT_REPORT.md](docs/PROJECT_REPORT.md) for architecture details

## 🎯 Quick Feature Tour

### For Voyagers:
1. Register → Auto-generated Voyager ID
2. Login → Access Dashboard
3. Browse Services → Order/Book
4. Track Orders → View History

### For Admin:
1. Login → Admin Dashboard
2. Manage Items → Add/Edit/Delete
3. View Voyagers → User Management
4. Monitor System → Dashboard Stats

### For Staff (Manager, Head Cook, Supervisor):
1. Login → Role Dashboard
2. View Orders/Bookings
3. Update Status
4. Process Requests

## 💡 Tips

- Use Chrome DevTools to debug issues
- Check Firebase Console for real-time database updates
- All actions are logged in Firebase under `/logs`
- Use different browsers/incognito for testing multiple roles simultaneously

## 🆘 Need Help?

- Check the complete [README.md](README.md)
- Review [Firebase Setup Guide](docs/FIREBASE_SETUP.md)
- See [Test Cases](docs/TEST_CASES.md) for expected behavior
- Check browser console for errors
- Review Firebase Console logs

## 🎉 You're Ready!

Your Cruise Ship Management System is now up and running! Start exploring the features and testing the workflows.

Happy Cruising! 🚢
