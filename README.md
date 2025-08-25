# URL Shortener Web App

A simple and stylish web application to shorten long URLs and track visits, built with React, Node.js, Express, and MongoDB.

## Features

- **User Side:**
  - Input a long URL and receive a shortened version
  - Visiting the short URL redirects to the original
- **Admin Page:**
  - Lists all shortened URLs
  - Tracks how many times each short URL was visited

## Technologies Used
- **Frontend:** React
- **Backend:** Node.js, Express
- **Database:** MongoDB (with Mongoose)

## Setup Instructions

### Prerequisites
- Node.js & npm
- MongoDB (running locally)

### 1. Clone or Download the Project
Place all files in a folder (e.g., `proj`).

### 2. Install Backend Dependencies
```
cd backend
npm install
```

### 3. Start MongoDB
Make sure MongoDB is running locally. You can start it with:
```
net start MongoDB
```
Or use MongoDB Compass or your preferred method.

### 4. Start the Backend Server
```
node server.js
```
The backend will run on `http://localhost:3000`.

### 5. Install Frontend Dependencies
```
cd ../frontend
npm install
```

### 6. Start the Frontend
```
npm start
```
If port 3000 is busy, React will prompt to use another port (e.g., 3001). Accept it.

### 7. Access the App
- User page: `http://localhost:3001` (or the port React chooses)
- Admin page: Click "Admin Page" button in the app

## API Endpoints
- `POST /api/shorten` — Accepts `{ originalUrl }` and returns `{ shortUrl }`
- `GET /:shortCode` — Redirects to the original URL
- `GET /api/admin/urls` — Returns all shortened URLs and their visit counts

## Project Structure
```
proj/
  backend/
    models/Url.js
    server.js
    package.json
  frontend/
    src/
      App.js
      AdminPage.js
      App.css
      ...
    public/
      index.html
    package.json
  README.md
```

## Customization
- The frontend uses modern styles (glassmorphism, gradients, animations).
- You can further enhance the UI in `App.css`.

## Troubleshooting
- If you see only HTML and no styles, ensure `App.css` is imported in `App.js`.
- Make sure MongoDB is running before starting the backend.
- Check browser console for errors if something doesn't work.

## License
MIT
