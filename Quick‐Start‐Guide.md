# Quick Start Guide

## Local Development Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/alpha-chats.git
   cd alpha-chats

2. Install dependencies: 
   ```bash
   npm run install:all

3. Set up environment variables (see [Configuration](https://configuration/))

4. Start development servers:
   ```bash
   npm run dev

5. Access the application:

    Frontend: http://localhost:5173/
    Backend API: http://localhost:4000/

6. First-Time User Flow
   1. Register an account
   2. Verify your email (if implemented)
   3. Log in with your credentials
   4. Start chatting!

 
---

### **Frontend-Architecture.md**
```markdown
# Frontend Architecture

## Component Structure
src/
├── components/
│ ├── MessageArea.jsx # Chat interface with message list and input
│ ├── SideBar.jsx # Navigation and user list
│ ├── ThemeToggle.jsx # Theme switcher
│ └── LoadingSpinner.jsx # Visual feedback for async operations
├── pages/
│ ├── Home.jsx # Main chat view
│ ├── Login.jsx # Authentication form
│ ├── Profile.jsx # User profile editor
│ └── SignUp.jsx # Registration form


## Key Patterns

1. **Socket Management**
   - Centralized in `src/Hooks/useSocket.js`
   - Automatically reconnects on failure
   - Global event listeners

2. **State Management**
   - Redux for global state (user auth, theme)
   - Local state for UI-specific data

3. **Theme System**
   - Context API for theme propagation
   - CSS variables for dynamic theming