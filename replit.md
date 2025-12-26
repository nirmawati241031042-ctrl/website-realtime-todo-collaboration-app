# Realtime To-Do Collaboration App

## Overview
A real-time collaborative to-do list application built with Node.js, Express, and Socket.io. Multiple users can join rooms and collaborate on to-do lists with live synchronization.

## Tech Stack
- **Backend**: Node.js with Express
- **Real-time**: Socket.io for WebSocket communication
- **Frontend**: Vanilla HTML/CSS/JavaScript
- **Data Storage**: In-memory (Map-based room storage)

## Project Structure
```
/
├── server.js      # Express + Socket.io server
├── index.html     # Frontend UI
├── client.js      # (Unused) Alternative client code
├── package.json   # Dependencies
└── replit.md      # This file
```

## Running the Application
The server runs on port 5000 and serves static files from the project root.

```bash
node server.js
```

## Features
- Join rooms with custom names
- Add, edit, toggle, and delete to-do items
- Real-time synchronization across all connected clients in a room

## Deployment
Configured for VM deployment due to WebSocket requirements for persistent connections.
