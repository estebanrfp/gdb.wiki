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

## File Streaming

File streaming allows peers to send and receive files in real time, with support for metadata annotation, progress updates, and secure encryption. This feature is ideal for applications like file-sharing platforms, collaborative tools, or any system that requires efficient and secure file transfers between users.

### Key Features

- **Metadata Support**: Files can be annotated with metadata (e.g., file name, type) to provide context about the transmitted data.
- **Progress Updates**: Real-time progress tracking enables users to monitor the status of file transfers, both as a sender and receiver.
- **Encryption**: End-to-end encryption ensures that file transfers are secure, protecting sensitive data during transmission.
- **Dynamic Peer Management**: The system dynamically handles peer connections, ensuring seamless file sharing even as peers join or leave the room.

---

### Example: Real-Time File Streaming

Below is an example of how to implement real-time file streaming using the database's streaming feature:

```javascript
// Import the database library
import { GraphDB } from "../dist/index.js";

// Initialize the database and create a secure room with encryption
const db = new GraphDB('file-room', { password: 'secure-password' });

// Create an action for sending and receiving files
const [sendFile, getFile, onFileProgress] = db.room.makeAction('file');

// Handle incoming files
getFile((data, peerId, metadata) => {
  console.log(`Received a file (${metadata.name}) from ${peerId} with type ${metadata.type}`);
  alert(`Received a file: ${metadata.name} (${metadata.type})`);
});

// Listen for progress updates as a receiver
onFileProgress((percent, peerId, metadata) => {
  console.log(`${percent * 100}% done receiving ${metadata.name} from ${peerId}`);
});

// Handle file selection and sending
document.getElementById('fileInput').addEventListener('change', async (event) => {
  const file = event.target.files[0];
  if (!file) return;

  // Read the file as an ArrayBuffer
  const buffer = await file.arrayBuffer();

  // Send the file to all peers with metadata and progress updates
  await sendFile(
    buffer,
    null, // Send to all peers
    { name: file.name, type: file.type }, // Metadata
    (percent, peerId) => {
      console.log(`${percent * 100}% done sending to ${peerId}`);
    }
  );

  console.log('File sent successfully!');
});
```
### Explanation

1. **File Selection**:
   - The user selects a file using an `<input type="file">` element.
   - The file is read as an `ArrayBuffer` using the `FileReader` API for efficient binary transmission.

2. **Metadata Support**:
   - Metadata (e.g., file name and MIME type) is passed as a third argument to the `sendFile` method. This provides context about the file being sent.

3. **Broadcasting Files**:
   - The `sendFile` method broadcasts the file to all peers in the room. You can target specific peers by passing an array of peer IDs instead of `null`.

4. **Receiving Files**:
   - Incoming files are handled by the `getFile` callback, which provides access to the file data, peer ID, and metadata.

5. **Progress Updates**:
   - Progress updates are available for both senders and receivers using the `onFileProgress` callback. This allows you to display progress bars or other visual indicators.

6. **Encryption**:
   - The room is initialized with a password to enable secure end-to-end encryption. This ensures that file data is protected during transmission.

7. **Dynamic Peer Management**:
   - The system dynamically handles peer connections, ensuring that files are sent to all active peers and cleaning up resources when peers leave.

---

### Use Cases

- **Collaborative Tools**: Share documents, images, or other files in real time during collaborative sessions.
- **File-Sharing Platforms**: Enable users to exchange files securely and efficiently.
- **Remote Work**: Facilitate seamless file transfers between remote team members.

---

### Best Practices

- **File Size Limits**: Implement size limits to prevent large files from overwhelming the network or browser memory.
- **Progress Feedback**: Always provide progress updates to improve the user experience, especially for large file transfers.
- **Error Handling**: Add error handling to manage cases where file transfers fail due to network issues or peer disconnections.
- **Encryption**: Use encryption to protect sensitive files during transmission, especially in public or untrusted environments.

---

### Encryption Details

Once peers are connected, all communications are end-to-end encrypted. During the initial connection process, peers' session descriptions (SDPs) are encrypted using a key derived from the app ID and room ID. For enhanced security, you can pass a `password` parameter in the app configuration object. This password is used to derive the encryption key, ensuring that only authorized peers can decrypt the data.

Example:
```javascript
const db = new GraphDB('file-room', { password: 'secure-password' });
```
This approach prevents plaintext session data from appearing in logs and ensures that even relay operators cannot reverse-engineer the encryption key.

### Progress Updates for Multiple Transfers

Since a peer can send multiple files in parallel, it is important to differentiate between individual transfers. This can be achieved by including a unique identifier in the metadata for each file. The unique ID allows both the sender and receiver to track progress updates for specific files.

#### Example: Sending Files with Unique Identifiers

When sending a file, include a unique identifier (e.g., `id`) in the metadata:

```javascript
sendFile(buffer, null, { 
  name: 'example.pdf', 
  type: 'application/pdf', 
  id: 'unique-id-123' 
});

This unique ID ensures that each file transfer can be tracked independently, even if multiple transfers are happening simultaneously.

Example: Receiving Progress Updates
On the receiving side, use the unique ID from the metadata to associate progress updates with specific files:

```javascript
This unique ID ensures that each file transfer can be tracked independently, even if multiple transfers are happening simultaneously.

Example: Receiving Progress Updates
On the receiving side, use the unique ID from the metadata to associate progress updates with specific files:
```

By leveraging the unique identifier, you can ensure that progress updates are correctly attributed to the corresponding file, providing a clear and organized user experience.

Handling Multiple Simultaneous Transfers
For applications that handle multiple simultaneous transfers, you can maintain a mapping of file IDs to their respective progress states. For example:

```javascript

const fileProgress = {};

onFileProgress((percent, peerId, metadata) => {
  const fileId = metadata.id;

  // Store or update the progress for the specific file
  fileProgress[fileId] = percent;

  console.log(
    `File ${metadata.name} (ID: ${fileId}) is ${percent * 100}% complete`
  );

  // Optionally, update the UI for the specific file
  updateUIForFile(fileId, percent);
});
```

This approach ensures that each file's progress is tracked independently, even when multiple files are being sent or received at the same time.