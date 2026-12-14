# VibeChat - Real-Time Chat Application

VibeChat is a full-stack messaging application built using the MERN stack and Socket.io. It provides an interactive and responsive platform for communication between users.

## Features

- User registration and login
- Secure JWT authentication
- Password encryption using bcrypt
- Socket.io messaging integration
- Online and offline user status
- Persistent chat history
- Cloudinary image sharing integration
- Profile picture customization
- 32 customizable UI themes
- Responsive user interface
- Protected routes
- Global state management using Zustand

## Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript
- React.js
- Tailwind CSS
- DaisyUI
- Zustand
- Vite

### Backend
- Node.js
- Express.js
- Socket.io
- REST APIs

### Database
- MongoDB

### Authentication and Storage
- JWT
- bcrypt
- HTTP-only Cookies
- Cloudinary

## Architecture

- React.js handles the frontend interface.
- Node.js and Express.js manage backend operations and REST APIs.
- MongoDB stores user information and messages.
- Socket.io handles real-time communication.
- Zustand manages global application state.
- Cloudinary handles media storage.

## Installation

Clone the repository:

```bash
git clone https://github.com/priyanshumanik1-sudo/vibechat.git
cd vibechat
```

Install backend dependencies:

```bash
cd backend
npm install
npm run dev
```

Install frontend dependencies in a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Configure the required environment variables before running the application.

## Future Improvements

- Typing indicators
- Message read receipts
- Group chat functionality
- Unread message notifications
- Improved error handling

## Deployment

- Frontend: Vercel
- Backend: Render

## Developer

Priyanshu Manik

GitHub: https://github.com/priyanshumanik1-sudo


## Application Screenshots

### Login Page
![Login Page](login.png.png)

### Chat Interface
![Chat Interface](chat.png.png)

### Theme Customization
![Theme Customization](themes.png.png)
