Real-time Code Collaboration

```javascript
// collab-server.js
socket.on('codeChange', (data) => {
  broadcastToRoom(data.room, 'codeUpdate', data);
});
```

**Features:**
- Live cursor positions
- Concurrent editing
- Change history
- Conflict resolution

Deploy: `docker-compose up`
Tech: Socket.io + React + Node

# PR Update: 2025-11-01 13:18:20
