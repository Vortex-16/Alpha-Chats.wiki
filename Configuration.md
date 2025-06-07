<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  
</head>
<body>
  <h1>⚙️ Alpha-Chats: Configuration</h1>
  <p>This page outlines all configuration and environment variables required to run Alpha-Chats locally or in production.</p>

  <h2>🧪 Frontend Environment (.env)</h2>
  <ul>
    <li><code>VITE_API_URL</code> – Base URL for the backend API (e.g., http://localhost:4000)</li>
    <li><code>VITE_SOCKET_URL</code> – URL for Socket.IO server (e.g., ws://localhost:4000)</li>
  </ul>

  <h2>🖥️ Backend Environment (.env)</h2>
  <ul>
    <li><code>MONGO_URL</code> – MongoDB connection string</li>
    <li><code>JWT_SECRET</code> – Secret key for JWT token signing</li>
    <li><code>CLOUDINARY_CLOUD_NAME</code> – Cloudinary account name</li>
    <li><code>CLOUDINARY_API_KEY</code> – Cloudinary API Key</li>
    <li><code>CLOUDINARY_API_SECRET</code> – Cloudinary API Secret</li>
    <li><code>NODE_ENV</code> – development or production</li>
    <li><code>PORT</code> – Port to run backend server (default: 4000)</li>
  </ul>

  <h2>🌍 CORS Setup (Backend)</h2>
  <p>Ensure that allowed origins are configured correctly in <code>cors</code> middleware to avoid browser CORS errors.</p>

  <h2>🧱 Cloudinary Setup</h2>
  <p>Visit <a href="https://cloudinary.com/">cloudinary.com</a> and create an account. Add credentials in backend <code>.env</code>.</p>

  <h2>💡 Notes</h2>
  <ul>
    <li>Never commit `.env` files to GitHub.</li>
    <li>Use `.env.example` for shared config format.</li>
    <li>Production environment may need secrets stored in Railway/Vercel dashboards.</li>
  </ul>
</body>
</html>
