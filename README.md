# Flight Booking Web Application

A full-stack web application for online flight booking. Users can browse flight categories, view flight details, book tickets and complete the checkout. The project was built during the SmartInternz externship in Full Stack Development (Jan – May 2023).

## Tech stack

| Part | Technology |
|------|------------|
| Front end (`client/`) | Angular 16, TypeScript |
| Back end (`server/`) | Node.js, Express |
| Database | MongoDB (Mongoose) |

## Project structure

```
flight-booking-main/
├── client/        Angular front end
│   └── src/app/components/
│       ├── home, about, contact
│       ├── header, footer
│       ├── login, owner-login
│       └── bookings
└── server/        Node.js / Express API
    └── src/
        ├── app.js
        ├── db/connect.js    MongoDB connection
        └── models/          Mongoose models
```

## Getting started

### Prerequisites
- Node.js and npm
- Angular CLI (`npm install -g @angular/cli`)
- A running MongoDB instance (local or MongoDB Atlas)

### 1. Back end
```bash
cd server
npm install
# set your MongoDB connection string in src/db/connect.js
npm run dev        # starts the server with nodemon (src/app.js)
```

### 2. Front end
```bash
cd client
npm install
ng serve
```
Open http://localhost:4200/ in your browser. The app reloads automatically when you change a source file.

## Features
- Browse flight categories and view flight details
- Book a ticket and complete the checkout
- User login and a separate owner login
- Bookings page, home, about and contact pages

## Notes
- This is a learning project created during an externship.
- Screenshots: _add a few screenshots of the home, login and bookings pages here._

## Author
Dharshitha Ankam
