# `joinRoom`

Adds the local user to a room, allowing other peers in the same namespace to open communication channels and send events. Calling `joinRoom()` multiple times with the same namespace will return the same room instance.

---

## Parameters

### 1. **`config`** *(Configuration Object)*
Contains the following keys:

- **`appId`** *(required)*  
  A unique string identifying your app.  
  - For **Supabase**, this should be your project URL.  
  - For **Firebase**, this should be the `databaseURL` from your Firebase config (see `firebaseApp` below for an alternative).

- **`password`** *(optional)*  
  A string to encrypt session descriptions via AES-GCM as they pass through the peering medium.  
  - If not set, session descriptions will be encrypted with a key derived from the `appId` and room name.  
  - A custom password must match between all peers in the room for them to connect.

- **`relayUrls`** *(optional, BitTorrent, Nostr, MQTT only)*  
  Custom list of URLs to bootstrap P2P connections:  
  - For BitTorrent: trackers.  
  - For Nostr: relays.  
  - For MQTT: brokers.  
  > These must support secure WebSocket connections.

- **`relayRedundancy`** *(optional, BitTorrent, Nostr, MQTT only)*  
  An integer specifying how many torrent trackers to connect to simultaneously in case some fail.  
  > Passing a `relayUrls` option will cause this option to be ignored.

- **`rtcConfig`** *(optional)*  
  Specifies a custom `RTCConfiguration` for all peer connections.

- **`turnConfig`** *(optional)*  
  Specifies a custom list of TURN servers to use (see Connection Issues section). Each item in the list should correspond to an ICE server config object.  
  > When passing a TURN config like this, Trystero's default STUN servers will also be used. To override this and use both custom STUN and TURN servers, pass the config via the `rtcConfig.iceServers` option instead.

- **`rtcPolyfill`** *(optional)*  
  Use this to pass a custom `RTCPeerConnection`-compatible constructor. Useful for running outside of a browser, such as in Node.js (still experimental).

- **`supabaseKey`** *(required, Supabase only)*  
  Your Supabase project's anon public API key.

- **`firebaseApp`** *(optional, Firebase only)*  
  You can pass an already initialized Firebase app instance instead of an `appId`. Normally, Trystero initializes a Firebase app based on the `appId`, but this will fail if you've already initialized it elsewhere.

- **`rootPath`** *(optional, Firebase only)*  
  A string specifying the path where Trystero writes its matchmaking data in your database (`'__trystero__'` by default). Useful if you want to run multiple apps using the same database without worrying about namespace collisions.

- **`libp2pConfig`** *(optional, IPFS only)*  
  `Libp2pOptions` where you can specify a list of static peers for bootstrapping.

### 2. **`roomId`** *(string)*  
A string to namespace peers and events within a room.

### 3. **`onError(details)`** *(optional)*  
A callback function that will be called if the room cannot be joined due to an incorrect password.  
- `details` is an object containing `appId`, `roomId`, `peerId`, and `error` describing the error.

Returns an object with the following methods:

# Room Management and Peer Communication

## `leaveRoom()`
Removes the local user from the room and unsubscribes from room events.

---

## `getPeers()`
Returns a map of `RTCPeerConnections` for the peers present in the room (excluding the local user). The keys of this object are the respective peers' IDs.

---

## `addStream(stream, [targetPeers], [metadata])`
Broadcasts a media stream to other peers.

- **`stream`**  
  A `MediaStream` containing audio and/or video to send to peers in the room.

- **`targetPeers`** *(optional)*  
  If specified, the stream is sent only to the target peer ID (string) or list of peer IDs (array).

- **`metadata`** *(optional)*  
  Additional metadata (any serializable type) to be sent with the stream. Useful when sending multiple streams so recipients can distinguish between them (e.g., webcam vs. screen capture).  
  > To broadcast a stream to all peers with metadata, pass `null` as the second argument.

---

## `removeStream(stream, [targetPeers])`
Stops sending a previously sent media stream to other peers.

- **`stream`**  
  A previously sent `MediaStream` to stop sending.

- **`targetPeers`** *(optional)*  
  If specified, the stream is removed only from the target peer ID (string) or list of peer IDs (array).

---

## `addTrack(track, stream, [targetPeers], [metadata])`
Adds a new media track to an existing stream.

- **`track`**  
  A `MediaStreamTrack` to add to an existing stream.

- **`stream`**  
  The target `MediaStream` to attach the new track to.

- **`targetPeers`** *(optional)*  
  If specified, the track is sent only to the target peer ID (string) or list of peer IDs (array).

- **`metadata`** *(optional)*  
  Additional metadata (any serializable type) to be sent with the track. See `addStream()` metadata notes for more details.

---

## `removeTrack(track, stream, [targetPeers])`
Removes a media track from a stream.

- **`track`**  
  The `MediaStreamTrack` to remove.

- **`stream`**  
  The `MediaStream` the track is attached to.

- **`targetPeers`** *(optional)*  
  If specified, the track is removed only from the target peer ID (string) or list of peer IDs (array).

---

## `replaceTrack(oldTrack, newTrack, stream, [targetPeers])`
Replaces a media track with a new one.

- **`oldTrack`**  
  The `MediaStreamTrack` to remove.

- **`newTrack`**  
  A `MediaStreamTrack` to attach.

- **`stream`**  
  The `MediaStream` the `oldTrack` is attached to.

- **`targetPeers`** *(optional)*  
  If specified, the track is replaced only for the target peer ID (string) or list of peer IDs (array).

---

## `onPeerJoin(callback)`
Registers a callback function that will be called when a peer joins the room. If called more than once, only the latest callback registered will be executed.

- **`callback(peerId)`**  
  Function to run whenever a peer joins, called with the peer's ID.

**Example:**
```javascript
room.onPeerJoin((peerId) => {
  console.log(`Peer joined: ${peerId}`);
});
```

## `onPeerLeave(callback)`
Registers a callback function that will be called when a peer leaves the room. If called more than once, only the latest callback registered will be executed.

- **`callback(peerId)`**  
  Function to run whenever a peer leaves, called with the peer's ID.

**Example:**
```javascript
room.onPeerLeave((peerId) => {
  console.log(`${peerId} left`);
});
```
## `onPeerStream(callback)`
Registers a callback function that will be called when a peer sends a media stream. If called more than once, only the latest callback registered will be executed.

- **`callback(stream, peerId, metadata)`**  
  Function to run whenever a peer sends a media stream. It is called with the peer's `stream`, `peerId`, and optional `metadata` (see `addStream()` above for details).

**Example:**
```javascript
room.onPeerStream((stream, peerId) => {
  console.log(`Got stream from ${peerId}`, stream);
});
```
## `onPeerTrack(callback)`
Registers a callback function that will be called when a peer sends a media track. If called more than once, only the latest callback registered will be executed.

- **`callback(track, stream, peerId, metadata)`**  
  Function to run whenever a peer sends a media track. It is called with the peer's `track`, attached `stream`, `peerId`, and optional `metadata` (see `addTrack()` above for details).

**Example:**
```javascript
room.onPeerTrack((track, stream, peerId) => {
  console.log(`Got track from ${peerId}`, track);
});
```

# `makeAction(actionId)`

Listen for and send custom data actions.

- **`actionId`**  
  A string to register this action consistently among all peers.  

Returns an array of three functions:  

---

## 1. **Sender**
Sends data to peers and returns a promise that resolves when all target peers are finished receiving the data.

### Parameters:
- **`data`**  
  Any value to send (primitive, object, binary). Serialization and chunking are handled automatically. Binary data (e.g., `Blob`, `TypedArray`) is received by other peers as an `ArrayBuffer`.

- **`targetPeers`** *(optional)*  
  - A peer ID (string),  
  - An array of peer IDs, or  
  - `null` (indicating sending to all peers in the room).

- **`metadata`** *(optional)*  
  If the data is binary, you can send an optional metadata object describing it (see **Binary metadata**).

- **`onProgress`** *(optional)*  
  A callback function called as every chunk for every peer is transmitted. The function is called with:  
  - A value between `0` and `1` (progress percentage).  
  - A `peerId`.  
  > See **Progress updates** for an example.

---

## 2. **Receiver**
Registers a callback function that runs when data for this action is received from other peers.

### Parameters:
- **`data`**  
  The value transmitted by the sending peer. Deserialization is handled automatically (e.g., a number will be received as a number, an object as an object, etc.).

- **`peerId`**  
  The ID string of the sending peer.

- **`metadata`** *(optional)*  
  Optional metadata object supplied by the sender if the data is binary (e.g., a filename).

---

## 3. **Progress Handler**
Registers a callback function that runs when partial data is received from peers. Useful for tracking large binary transfers.

### Parameters:
- **`percent`**  
  A number between `0` and `1` indicating the percentage complete of the transfer.

- **`peerId`**  
  The ID string of the sending peer.

- **`metadata`** *(optional)*  
  Optional metadata object supplied by the sender.

---

## Example:

```javascript
const [sendCursor, getCursor] = room.makeAction('cursormove');

// Send cursor position on mouse move
window.addEventListener('mousemove', (e) => {
  sendCursor([e.clientX, e.clientY]);
});

// Update peer cursor positions
getCursor(([x, y], peerId) => {
  const peerCursor = cursorMap[peerId];
  peerCursor.style.left = x + 'px';
  peerCursor.style.top = y + 'px';
});
```
# `ping(peerId)`

Measures the latency to a specific peer by calculating the round-trip time.

- **`peerId`**  
  The ID string of the target peer.

Returns a promise that resolves to the round-trip time in milliseconds.

---

## Example:

```javascript
// Log round-trip time every 2 seconds
room.onPeerJoin((peerId) => {
  setInterval(async () => {
    console.log(`Took ${await room.ping(peerId)}ms`);
  }, 2000);
});
```
# `selfId`

A unique ID string that other peers will use to identify the local user globally across rooms.

---

# `getRelaySockets()`

*(BitTorrent, Nostr, MQTT only)*  
Returns an object where relay URLs are mapped to their corresponding WebSocket connections. This can be useful for checking the state of the user's connection to the relays and handling any connection failures.

---

## Example:

```javascript
console.log(trystero.getRelaySockets());
// => {
//  "wss://tracker.webtorrent.dev": WebSocket,
//  "wss://tracker.openwebtorrent.com": WebSocket
// }
```

