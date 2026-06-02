# Messaging & Friends App

A full-stack messaging application where users can add friends, chat in real-time, make voice/video calls, and create group chats.

## Features

- 👥 **Friend Management** - Add, remove, and manage friends
- 💬 **Direct Messaging** - Real-time one-on-one conversations
- 👫 **Group Chats** - Create and manage group conversations
- 📞 **Voice Calls** - Peer-to-peer voice calling
- 📹 **Video Calls** - Peer-to-peer video calling
- 🔐 **Authentication** - User registration and login
- ⚡ **Real-time Updates** - WebSocket-powered instant messaging

## Tech Stack

### Backend
- **Node.js + Express** - Server framework
- **MongoDB** - Database
- **Socket.io** - Real-time communication
- **WebRTC** - Peer-to-peer calling
- **JWT** - Authentication

### Frontend
- **React** - UI framework
- **Socket.io Client** - Real-time client
- **Tailwind CSS** - Styling
- **React Router** - Navigation

## Project Structure

```
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Message.js
│   │   ├── Chat.js
│   │   └── Call.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── users.js
│   │   ├── messages.js
│   │   ├── chats.js
│   │   └── calls.js
│   ├── middleware/
│   │   └── auth.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── messageController.js
│   │   └── chatController.js
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── App.js
│   │   └── index.js
│   ├── package.json
│   └── public/
└── README.md
```

## Installation

### Backend Setup

```bash
cd backend
npm install
npm start
```

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

## Environment Variables

Create `.env` file in backend directory:

```
MONGODB_URI=mongodb://localhost:27017/messaging-app
JWT_SECRET=your_secret_key
PORT=5000
FRONTEND_URL=http://localhost:3000
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Users
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get user profile
- `PUT /api/users/:id` - Update user profile

### Friends
- `POST /api/users/:id/friends` - Add friend
- `DELETE /api/users/:id/friends/:friendId` - Remove friend
- `GET /api/users/:id/friends` - Get friends list

### Messages
- `POST /api/messages` - Send message
- `GET /api/messages/:chatId` - Get messages for chat

### Chats
- `POST /api/chats` - Create chat
- `GET /api/chats` - Get user's chats
- `PUT /api/chats/:id` - Update chat
- `DELETE /api/chats/:id` - Delete chat

### Calls
- `POST /api/calls` - Initiate call
- `PUT /api/calls/:id` - Update call status

## WebSocket Events

- `connect` - User connects
- `send_message` - Send a message
- `receive_message` - Receive a message
- `typing` - User is typing
- `call_initiated` - Call initiated
- `call_answered` - Call answered
- `call_ended` - Call ended
- `ice_candidate` - WebRTC ICE candidate
- `offer` - WebRTC offer
- `answer` - WebRTC answer

## Usage

1. Register a new account
2. Search and add friends
3. Start a direct chat or create a group
4. Send messages in real-time
5. Initiate voice/video calls with friends

## Contributing

Feel free to fork and submit pull requests!

## License

MIT
