# Voxmeet: Video Conferencing App

A real-time video conferencing app with peer-to-peer audio/video calls, screen sharing and in-call chat.

**Live:** https://apnafrontend-lcb3.onrender.com
> Hosted on a free tier, so the first load may take ~30 seconds.

**Demo video:** [Watch on YouTube](<your-unlisted-youtube-link>)

![Voxmeet call](./screenshots/call.png)
![Screen sharing](./screenshots/screen-share.png)

## Features
- Peer-to-peer audio and video calls for 4-5 participants (tested)
- Screen sharing and camera toggle without dropping the active call
- In-call chat, stored in MongoDB so late joiners see earlier messages
- Meeting history saved per user
- Socket.IO signaling server for connection setup

## Tech Stack
React, Node.js, Express, Socket.IO, WebRTC, MongoDB, Mongoose

## How It Works
1. A user joins a room and the browser connects to the Socket.IO server.
2. The server relays **SDP offers and answers** between participants.
3. Browsers exchange **ICE candidates** through the server to find a network path.
4. Once connected, audio and video flow **directly between browsers** (peer-to-peer), not through the server.
5. Chat messages are saved to MongoDB, so someone who joins late loads the earlier messages.

## Run Locally

**Backend**
```bash
git clone https://github.com/Mansi-Kadam-1706/Voxmeet
cd Voxmeet/<backend-folder>
npm install
```
Create a `.env` file:
```
MONGO_URL=
PORT=
```
Then start it:
```bash
npm start
```

**Frontend**
```bash
cd ../<frontend-folder>
npm install
npm start
```
Open http://localhost:<port> in your browser.

## Known Limitations
- Tested on Microsoft Edge only
- Tested with 4-5 participants per call
- First load is slow on the free hosting tier

## Author
Mansi Kadam · [LinkedIn](https://linkedin.com/in/mansi-kadam-597182371) · kadammansi1706@gmail.com
