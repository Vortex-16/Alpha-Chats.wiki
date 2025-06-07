<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
</head>
<body>
  <h1>🗃️ Alpha-Chats: Database Schema Reference</h1>
  <p>This page outlines the MongoDB schemas used in the Alpha-Chats backend. Models are defined using Mongoose and stored in <code>backend/models/</code>.</p>

  <h2>👤 User Schema (<code>user.model.js</code>)</h2>
  <pre>
{
  _id: ObjectId,
  userName: String,
  github: String,
  profileUrl: String,
  password: String (hashed),
  createdAt: Date,
  updatedAt: Date
}
  </pre>

  <h2>💬 Message Schema (<code>message.model.js</code>)</h2>
  <pre>
{
  _id: ObjectId,
  message: String,
  messageType: "text" | "image",
  sender: ObjectId (ref: User),
  receiver: ObjectId (ref: User),
  conversationId: ObjectId (ref: Conversation),
  createdAt: Date
}
  </pre>

  <h2>📨 Conversation Schema (<code>conversation.model.js</code>)</h2>
  <pre>
{
  _id: ObjectId,
  participants: [ObjectId, ObjectId], // User IDs
  lastMessage: ObjectId (ref: Message),
  updatedAt: Date
}
  </pre>

  <h2>📌 Notes</h2>
  <ul>
    <li>All models include timestamps by default.</li>
    <li>MongoDB indexes are applied to <code>participants</code> and <code>sender</code> fields for performance.</li>
    <li>Schema files are stored in <code>backend/models/</code>.</li>
  </ul>
</body>
</html>
