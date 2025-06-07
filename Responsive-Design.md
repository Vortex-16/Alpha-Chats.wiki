<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
</head>
<body>
  <h1>📱 Alpha-Chats: Responsive Design Guide</h1>
  <p>This page explains how Alpha-Chats is made responsive across various devices, and how developers can maintain or extend responsive behaviors.</p>

  <h2>🧰 Technologies Used</h2>
  <ul>
    <li><strong>CSS Flexbox & Grid:</strong> Used for layout structure in chat, sidebar, and message area</li>
    <li><strong>Media Queries:</strong> Ensures adaptability for tablets and mobile screens</li>
    <li><strong>CSS Modules / Tailwind (if used):</strong> Modular styling for responsive components</li>
  </ul>

  <h2>💬 Chat Page Responsiveness</h2>
  <ul>
    <li>Sidebar collapses on small screens</li>
    <li>MessageArea expands to full width on mobile</li>
    <li>Message input adapts to keyboard and screen height</li>
  </ul>

  <h2>🖥️ Desktop Layout</h2>
  <ul>
    <li>Sidebar always visible</li>
    <li>Two-column layout</li>
    <li>Hover effects and wider padding/margins</li>
  </ul>

  <h2>📱 Mobile Layout</h2>
  <ul>
    <li>One-column full-screen chat mode</li>
    <li>Menu toggle icon shows/hides sidebar</li>
    <li>Text wraps in chat bubbles; emoji picker scales down</li>
  </ul>

  
![Mobile](https://github.com/user-attachments/assets/88f13c54-c980-4fbf-9914-1d53a60530cb)
![Nothing](https://github.com/user-attachments/assets/f22287dd-f372-41e8-be91-fc0fe04b1ce1)


  <h2>🔍 Testing Tools</h2>
  <ul>
    <li>Chrome DevTools: Responsive mode toggle</li>
    <li>BrowserStack or Responsively App</li>
    <li>Manually resizing window during development</li>
  </ul>

  <h2>📌 Best Practices</h2>
  <ul>
    <li>Design mobile-first, then scale up</li>
    <li>Use relative units (%, rem, vw) instead of px</li>
    <li>Test on at least 3 breakpoints (mobile, tablet, desktop)</li>
  </ul>

  <h2>✅ Status</h2>
  <ul>
    <li>Fully responsive across common screen sizes</li>
    <li>Ready for PWA and mobile-first improvements</li>
  </ul>
</body>
</html>
