# Streaming

The **Streaming** feature in our database enables real-time communication and data synchronization between connected peers. This functionality is particularly useful for applications that require live updates, such as collaborative tools, multiplayer games, or real-time tracking systems.

## Overview

Streaming allows peers (clients) to send and receive data in real time through a shared communication channel. Each peer can publish data to the channel, and all other connected peers will receive the updates instantly. This ensures that all participants in the system stay synchronized with minimal latency.

### Key Concepts

- **Peers**: Clients connected to the same communication channel. Each peer has a unique identifier (`peerId`) to distinguish it from others.
- **Channels**: Logical communication pathways where data is exchanged. Peers subscribe to a channel to send and receive messages.
- **Actions**: Predefined methods for sending and receiving data. These actions encapsulate the logic for publishing and subscribing to updates.

## How It Works

1. **Initialization**:
   - A peer initializes a connection to the database and joins a specific channel.
   - The channel is identified by a unique name, which ensures that only relevant peers are grouped together.

2. **Data Publishing**:
   - A peer can publish data to the channel using a predefined action.
   - The data is broadcast to all other peers subscribed to the same channel.

3. **Data Subscription**:
   - Peers can subscribe to incoming data updates from the channel.
   - When new data is received, the peer processes it according to its application logic.

4. **Peer Lifecycle**:
   - Peers can join or leave the channel dynamically.
   - The system provides lifecycle hooks to notify when a peer joins or leaves, enabling you to manage the state of connected clients.

## Use Cases

- **Real-Time Collaboration**: Enable multiple users to edit or interact with shared content simultaneously, such as collaborative whiteboards or document editors.
- **Live Tracking**: Track the movement or status of objects in real time, such as GPS tracking or game character positions.
- **Notifications**: Broadcast alerts or updates to all connected clients instantly.

## Example Workflow

Below is a generic example demonstrating how to use the Streaming feature in your application:

```javascript
// Import the database library
import { GraphDB } from "your-database-library";

// Initialize the database and create a channel
const db = new GraphDB('example-channel');
const [sendData, getData] = db.room.makeAction("example-action");

// Log peer lifecycle events
db.room.onPeerJoin(peerId => console.log(`${peerId} joined the channel`));
db.room.onPeerLeave(peerId => console.log(`${peerId} left the channel`));

// Publish data to the channel
function publishData(data) {
  console.log(`Publishing data: ${JSON.stringify(data)}`);
  sendData(data);
}

// Subscribe to incoming data
getData((data, peerId) => {
  console.log(`Received data from ${peerId}: ${JSON.stringify(data)}`);
  // Process the received data here
});

// Example usage
window.addEventListener('userAction', (event) => {
  const data = { action: event.type, payload: event.detail };
  publishData(data); // Send user action data to all peers
});

```

## Audio Streaming

Audio streaming allows peers to broadcast their microphone audio to other connected peers in real time. This is ideal for applications like voice chat, conference calls, or live audio broadcasting.

### Example: Real-Time Audio Streaming

Below is an example of how to implement real-time audio streaming using the database's streaming feature:

```javascript
// Object to store audio instances for each peer
const peerAudios = {};

// Get access to the user's microphone
navigator.mediaDevices.getUserMedia({ audio: true, video: false })
  .then(selfStream => {
    // Send the stream to peers currently in the room
    db.room.addStream(selfStream);

    // Send the stream to peers who join later
    db.room.onPeerJoin(peerId => db.room.addStream(selfStream, peerId));
  })
  .catch(error => console.error('Error accessing microphone:', error));

// Handle incoming audio streams from other peers
db.room.onPeerStream((stream, peerId) => {
  // Create an audio element for the incoming stream
  const audio = new Audio();
  audio.srcObject = stream;
  audio.autoplay = true;

  // Store the audio instance for future reference
  peerAudios[peerId] = audio;

  console.log(`Received audio stream from peer ${peerId}`);
});

// Clean up when a peer leaves
db.room.onPeerLeave(peerId => {
  if (peerAudios[peerId]) {
    peerAudios[peerId].pause(); // Pause the audio
    delete peerAudios[peerId]; // Remove the reference
  }
});

```

### Explanation

1. **Microphone Access**: The `getUserMedia` API captures the user's microphone audio.
2. **Broadcasting Audio**: The `addStream` method sends the audio stream to all peers in the room.
3. **Receiving Audio**: Incoming audio streams are played back using `<audio>` elements with `autoplay` enabled.
4. **Cleanup**: When a peer leaves, their audio stream is paused, and the reference is removed.

## Video Streaming

Video streaming allows peers to broadcast their webcam video to other connected peers in real time. This is ideal for applications like video conferencing, live streaming, or remote collaboration.

### Example: Real-Time Video Streaming

Below is an example of how to implement real-time video streaming using the database's streaming feature:

```javascript
// Object to store video elements for each peer
const peerVideos = {};
const videoContainer = document.getElementById('videos');

// Get access to the user's webcam
navigator.mediaDevices.getUserMedia({ audio: true, video: true })
  .then(selfStream => {
    // Send the stream to peers currently in the room
    db.room.addStream(selfStream);

    // Send the stream to peers who join later
    db.room.onPeerJoin(peerId => db.room.addStream(selfStream, peerId));
  })
  .catch(error => console.error('Error accessing webcam:', error));

// Handle incoming video streams from other peers
db.room.onPeerStream((stream, peerId) => {
  let video = peerVideos[peerId];

  // If this peer hasn't sent a stream before, create a video element
  if (!video) {
    video = document.createElement('video');
    video.autoplay = true;

    // Add the video element to the DOM
    videoContainer.appendChild(video);
  }

  // Set the incoming stream as the source for the video element
  video.srcObject = stream;

  // Store the video element for future reference
  peerVideos[peerId] = video;

  console.log(`Received video stream from peer ${peerId}`);
});

// Clean up when a peer leaves
db.room.onPeerLeave(peerId => {
  if (peerVideos[peerId]) {
    peerVideos[peerId].remove(); // Remove the video element from the DOM
    delete peerVideos[peerId]; // Delete the reference
  }
});

```

### Explanation

1. **Webcam Access**: The `getUserMedia` API captures the user's webcam video and audio.
2. **Broadcasting Video**: The `addStream` method sends the video stream to all peers in the room.
3. **Receiving Video**: Incoming video streams are displayed using `<video>` elements with `autoplay` enabled.
4. **Cleanup**: When a peer leaves, their video element is removed from the DOM, and the reference is deleted.