# PulseChat

**Real-Time Chat App**

A room-based chat app built with Node.js, Express and Socket.io. Users join a room and talk with everyone in it in real time.

## Business problem
Teams, communities and customer-support desks need instant, group-based communication. Polling a server for new messages is slow and wasteful, and users expect messages to appear the moment they're sent.

## The problem
Build a chat where:
- users can join a named room,
- messages reach everyone in the room instantly,
- everyone can see who's currently in the room, and when people join or leave.

## The solution
- **Server:** an Express app (`server.js`) with **Socket.io** WebSockets for two-way, low-latency messaging, using Socket.io rooms to scope messages.
- **User tracking:** helpers in `utils/users.js` keep track of who's in each room; `utils/messages.js` formats messages with usernames and timestamps.
- **Client:** static pages in `public/` with a sidebar listing room members, and a bot that announces joins and leaves.

![Chat room](https://github.com/JoshuaGodinho/ChatApp/assets/69786791/e034908d-2bfa-49de-91d2-7f289643fa7f)

![Users panel](https://github.com/JoshuaGodinho/ChatApp/assets/69786791/3f814d6a-ffe8-4161-8514-18591a16dbae)

![Join and leave notifications](https://github.com/JoshuaGodinho/ChatApp/assets/69786791/c96e9c67-8de2-4e8b-8430-c917e093996d)

## Impact
- Messages arrive instantly without page refreshes or polling.
- Rooms keep conversations focused, which fits team channels, classrooms or support queues.
- A lightweight base that can grow into a production chat with persistence and authentication.

## Future improvements
- Replace the announcement bot with an AI assistant that can answer questions in the room (for example, "what's the weather in Santa Clara today?").
- Persist message history in a database and add user accounts.

## Tech stack
Node.js, Express, Socket.io, HTML, CSS, JavaScript

## How to run
```bash
npm install
node server.js
```
Then open http://localhost:3000 in two browser windows and join the same room.
