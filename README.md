# 🎨 Collaborative AI-Agent Development Frontend

A cutting-edge React web application designed as a real-time collaborative IDE and workspace. It enables multiple developers to write code, chat with an integrated AI agent, and **execute web servers directly inside their browser** using **WebContainers API**.

This repository showcases state-of-the-art frontend patterns, including real-time WebSockets, client-side virtual sandboxes, custom markdown-to-code renderers, and robust state management.

---

## 🚀 Key Architectural Features & Frontend Patterns

1. **WebContainers Sandbox (In-Browser Server Running)**
   - Leverages **`@webcontainer/api`** to spin up an ephemeral, WebAssembly-based Node.js runtime inside the browser.
   - Allows installing NPM packages (`npm install`) and executing dev servers (`npm start`) client-side.
   - Listens to `"server-ready"` events and embeds the running application in an dynamic, interactive `<iframe>` address bar inside the workspace.

2. **Real-time WebSockets & Multi-User Synchronization**
   - Incorporates **`socket.io-client`** to maintain persistent connection with the backend.
   - Synchronizes workspace state, handles active user list updates, and pipes real-time chat messages between collaborators and the AI agent.

3. **Secure Routing & Context-Driven State Management**
   - **JWT Authentication Guard**: Custom routing logic wrapped in [UserAuth](file:///c:/Users/Vishal%20Sah/OneDrive/Desktop/Resume_Projects/ai-agent-collab-frontend/src/auth/UserAuth.jsx) ensures that protected routes (like `/project` and Home `/`) redirect to `/login` if authentication tokens are missing.
   - **React Context API**: Centralized [UserContext](file:///c:/Users/Vishal%20Sah/OneDrive/Desktop/Resume_Projects/ai-agent-collab-frontend/src/context/user.context.jsx) holds and provisions global user profile states, updating automatically upon login.

4. **Dynamic Code Highlighting & AI Markdown Parsing**
   - Utilizes `markdown-to-jsx` to parse rich responses from the AI agent.
   - Custom-overridden `<code />` block parser integrated with `highlight.js` to render syntactically highlighted code blocks dynamically.

5. **Tailwind CSS Styling & Responsive IDE Layout**
   - Engineered using **Tailwind CSS** for a dark-mode themed, fluid, glassmorphic layout.
   - Side-drawers for collaborator lists, split-pane layout for file tree explorer, text editor (using native `contentEditable` sync), and embedded emulator preview panels.

---

## 📁 Repository Directory Structure

```text
ai-agent-collab-frontend/
├── .env.example             # Environment template for frontend variables
├── .gitignore               # Ignored folders configuration
├── eslint.config.js         # ESLint style configuration
├── index.html               # Main entry HTML template
├── package.json             # Scripts & dependencies manifest
├── vite.config.js           # Vite configuration with Tailwind CSS integrations
├── public/                  # Public assets directory
└── src/
    ├── main.jsx             # React DOM bootstrap entrypoint
    ├── App.jsx              # Main React wrapper component
    ├── index.css            # Base Tailwind CSS directives
    ├── App.css              # Custom styling definitions
    ├── auth/
    │   └── UserAuth.jsx     # Route security wrapper component
    ├── context/
    │   └── user.context.jsx # React context providing active user profile
    ├── config/
    │   ├── axios.js         # Axios instance configured with JWT request interceptors
    │   ├── socket.js        # Socket.io connection helper client
    │   └── webContainer.js  # Singleton WebContainer bootstrapper
    ├── routes/
    │   └── AppRoutes.jsx    # React Router definitions (Home, Login, Register, Project)
    └── components/
        ├── Home.jsx         # Project creator & home landing page
        ├── Login.jsx        # Credentials login panel
        ├── Regester.jsx     # Registration page
        └── Project.jsx      # Core collaborative IDE and WebContainer workspace
```

---

## 🛠️ Getting Started

### Local Development Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment variables**
   Copy the example environment template and configure the URL to match your backend:
   ```bash
   cp .env.example .env
   ```
   Ensure `.env` contains:
   ```env
   VITE_API_URL=http://localhost:3000
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

---

## 💡 Tech Interview Q&A Cheatsheet (Prep Material)

### Q1: What are WebContainers and how do they work in this project?
- **WebContainers** are a WebAssembly-based micro-operating system that allows running Node.js environments directly inside web browsers.
- In this workspace, WebContainers are booted as a singleton. When the developer clicks **"Run"**, the workspace mounts the virtual file tree (populated by the AI agent's code edits) to the container, invokes `webContainer.spawn("npm", ["install"])` followed by `npm start`, and listens for the `"server-ready"` event to capture the local sandbox URL. It then loads this URL into an `<iframe>` for real-time app previewing.

### Q2: How does the Axios request interceptor handle stateless authentication?
- In [axios.js](file:///c:/Users/Vishal%20Sah/OneDrive/Desktop/Resume_Projects/ai-agent-collab-frontend/src/config/axios.js), we configure a request interceptor that fires before every HTTP request.
- The interceptor extracts the JWT token from `localStorage` (`localStorage.getItem('token')`) and appends it to the `Authorization` header as a `Bearer <token>` payload. This guarantees that all REST requests to protected endpoints (e.g. creating projects or listing users) are transparently authenticated without writing redundant header code in every service file.

### Q3: Why wrap React routes in a custom `UserAuth` component rather than basic routing?
- A default router renders matching components immediately, even if crucial user state or JWT tokens are missing, which leads to UI crashes and flash-of-unauthorized-content.
- The `UserAuth` wrapper acts as a declarative Guard. In `useEffect`, it checks for the presence of the `token` in `localStorage` and `user` context. If missing, it immediately invokes `navigate('/login')`. While validating, it displays a loading skeleton, ensuring that sensitive components like the IDE workspace are never parsed or executed for unauthorized visitors.

---

## 🔒 License
This project is open-source and available under the [MIT License](LICENSE).
