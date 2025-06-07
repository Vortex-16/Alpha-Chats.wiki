<h1>🗨️ Alpha-Chats: Chat Page</h1>
<p>The Chat Page is the central hub of the Alpha-Chats application where users engage in real-time one-on-one conversations. It is built with React and integrated seamlessly with Socket.IO for real-time communication.</p>

<h2>📌 Overview</h2>

![Chat](https://github.com/user-attachments/assets/7db839b3-58bd-4a4b-8d96-2a6fd24141af)

<ul>
  <li>Displays active conversations</li>
  <li>Renders real-time messages</li>
  <li>Typing indicators</li>
  <li>WebSocket communication</li>
  <li>File uploads (via Cloudinary)</li>
</ul>

<h2>🧱 Core Components Used</h2>
<table border="1">
  <tr><th>Component</th><th>Description</th></tr>
  <tr><td>MessageArea.jsx</td><td>Displays the conversation and input</td></tr>
  <tr><td>SideBar.jsx</td><td>Lists available users</td></tr>
  <tr><td>LoadingSpinner.jsx</td><td>Handles loading states</td></tr>
</table>

<h2>🔌 Real-Time Functionality (Socket.IO)</h2>
<h3>Client → Server</h3>
<ul>
  <li><code>socket.emit('join', userId)</code></li>
  <li><code>socket.emit('sendMessage', { recipientId, message, messageType, sender })</code></li>
  <li><code>socket.emit('typing', { recipientId, isTyping: true })</code></li>
</ul>
<h3>Server → Client</h3>
<ul>
  <li><code>socket.on('receiveMessage', handleIncomingMessage)</code></li>
  <li><code>socket.on('onlineUsers', updateUserList)</code></li>
  <li><code>socket.on('userTyping', showTypingStatus)</code></li>
</ul>

<h2>💬 Message Handling</h2>
<ul>
  <li><strong>GET</strong> /api/message/get/:recipientId?page=1&limit=50</li>
  <li><strong>POST</strong> /api/message/send/:recipientId</li>
</ul>
<pre>
{
  "message": "Hello!",
  "messageType": "text"
}
</pre>

<h2>🖼️ File Upload Support</h2>
<p>Supports uploading JPEG/PNG via Multer and Cloudinary. Errors may occur if <code>public/</code> folder is missing.</p>

<h2>⚙️ State Management</h2>
<ul>
  <li>Redux handles authentication and message state</li>
  <li>Global socket context via <code>socketManager.js</code></li>
</ul>

<h2>🔒 Security</h2>
<ul>
  <li>JWT Auth</li>
  <li>File validation</li>
  <li>Input sanitization</li>
  <li>Cloudinary file handling</li>
</ul>

<h2>🧪 Testing</h2>
<p>Run tests with:</p>
<pre>
npm run test:users
npm run test:all
</pre>

<h2>🚀 Deployment Notes</h2>
<ul>
  <li>Use Railway or Render for full WebSocket support</li>
  <li>Vercel-only disables real-time features</li>
</ul>

<h2>✅ Feature Status</h2>
<ul>
  <li>Real-time Messaging: ✅</li>
  <li>Typing Indicators: ✅</li>
  <li>File Uploads: ✅</li>
  <li>Socket Disconnection Fix: ✅</li>
</ul>

<h2>❤️ Credits</h2>
<p>Built by Vikash (Team Lead) & Archisman (Fullstack Dev)</p>
