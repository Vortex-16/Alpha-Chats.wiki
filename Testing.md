<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
</head>
<body>
  <h1>🧪 Alpha-Chats: Testing Guide</h1>
  <p>This page outlines how to test the Alpha-Chats platform, including backend APIs, real-time features, and full user flows.</p>

  <h2>📂 Available Test Scripts</h2>
  <ul>
    <li><code>npm run test:backend</code> – Run unit tests for backend logic</li>
    <li><code>npm run test:users</code> – Simulate user creation and login</li>
    <li><code>npm run test:all</code> – Full test suite</li>
  </ul>

  <h2>🔍 Test Types</h2>
  <ul>
    <li><strong>Unit Tests:</strong> Individual functions and modules (e.g., token generator, user controller)</li>
    <li><strong>Integration Tests:</strong> API endpoint testing using tools like Supertest</li>
    <li><strong>Socket.IO Tests:</strong> Send and receive events, simulate real-time chat</li>
    <li><strong>User Flow Tests:</strong> Simulate a real user login → send message → logout</li>
  </ul>

  <h2>🧰 Tools Used</h2>
  <ul>
    <li>Jest – JavaScript testing framework</li>
    <li>Supertest – HTTP assertions for Express</li>
    <li>Socket.IO-client – Simulates frontend socket events</li>
  </ul>

  <h2>🌐 Frontend Testing (Optional)</h2>
  <ul>
    <li>Use tools like <strong>React Testing Library</strong> or <strong>Cypress</strong></li>
    <li>Manual testing can be done in dev mode: <code>npm run dev</code></li>
  </ul>

  <h2>📌 Best Practices</h2>
  <ul>
    <li>Write tests for every new route, controller, or feature</li>
    <li>Keep test data minimal and reusable</li>
    <li>Mock external services like Cloudinary in unit tests</li>
  </ul>

  <h2>✅ Example Test: Send Message</h2>
  <pre>
POST /api/message/send/:recipientId
Headers: Authorization: Bearer &lt;token&gt;
Body:
{
  "message": "Hello there",
  "messageType": "text"
}
  </pre>
</body>
</html>
