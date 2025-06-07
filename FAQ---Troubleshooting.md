<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
</head>
<body>
  <h1>❓ Alpha-Chats: FAQ & Troubleshooting</h1>
  <p>Common errors, issues, and fixes when working with the Alpha-Chats app.</p>

  <h2>🔌 Socket.IO not connecting?</h2>
  <ul>
    <li>Ensure that <code>VITE_SOCKET_URL</code> in frontend <code>.env</code> matches your backend server URL.</li>
    <li>Use a WebSocket-supported host (Railway, Render). Vercel doesn’t support WebSockets.</li>
  </ul>

  <h2>📁 Error: ENOENT – public/vikash.jpg</h2>
  <ul>
    <li>The <code>public/</code> folder must exist before file uploads.</li>
    <li>Use <code>fs.existsSync</code> + <code>fs.mkdirSync</code> in your multer config to auto-create the folder.</li>
  </ul>

  <h2>🛑 JWT token expired or not found?</h2>
  <ul>
    <li>Ensure the token is being sent in headers: <code>Authorization: Bearer &lt;token&gt;</code>.</li>
    <li>Check your JWT expiration time (default is 1h – extend if needed).</li>
  </ul>

  <h2>🧪 MongoDB connection issues?</h2>
  <ul>
    <li>Verify your <code>MONGO_URL</code> is correct.</li>
    <li>For Atlas, allow your IP and use a valid connection string.</li>
  </ul>

  <h2>💡 Tip</h2>
  <p>Always check the terminal logs on both frontend and backend for detailed error messages.</p>
</body>
</html>
