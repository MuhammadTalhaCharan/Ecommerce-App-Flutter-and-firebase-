# E-Commerce App (Flutter + Firebase)

## Overview

This is a full-featured E-Commerce mobile application built using Flutter and Firebase. The app provides a smooth shopping experience where users can browse products, add items to cart, and manage orders with secure authentication and real-time backend support.

The project demonstrates modern mobile app development practices with a scalable architecture powered by Firebase services.

---

## Features

### 🛍️ Product Browsing

* View list of available products
* Product details with images and descriptions
* Category-based product organization

### 🛒 Cart System

* Add/remove products from cart
* Update product quantity
* Real-time cart calculation

### 🔐 Authentication

* User signup and login
* Secure Firebase Authentication
* Session management

### ☁️ Firebase Integration

* Firestore database for product storage
* Firebase Authentication for user management
* Real-time data synchronization

### 📱 User-Friendly UI

* Clean and modern Flutter interface
* Responsive design for all screen sizes
* Smooth navigation between screens

---

## Technologies Used

* Flutter
* Dart
* Firebase Authentication
* Cloud Firestore
* Firebase Storage
* Provider / State Management (if used)

---

## Project Workflow

1. User registers or logs in using Firebase Authentication.
2. Products are fetched from Firestore database.
3. User browses products and views details.
4. Items are added to cart and managed locally or via backend.
5. Cart total is calculated in real-time.
6. (Optional) Order placement is processed and stored in Firebase.

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/ecommerce-app.git
cd ecommerce-app
```

### Install Dependencies

```bash
flutter pub get
```

### Setup Firebase

* Create a Firebase project
* Add Android/iOS app in Firebase console
* Download `google-services.json` / `GoogleService-Info.plist`
* Place them in respective platform folders

### Run App

```bash
flutter run
```

---

## Future Enhancements

* Payment gateway integration (Stripe / JazzCash / EasyPaisa)
* Order tracking system
* Admin panel for product management
* Wishlist feature
* Push notifications
* Advanced search and filters

---

## Learning Outcomes

* Flutter mobile app development
* Firebase backend integration
* Authentication and user management
* State management in Flutter
* Real-world e-commerce architecture
* UI/UX design for mobile apps

---

## Author

Talha Ahmed

## License

This project is for educational and portfolio purposes.
