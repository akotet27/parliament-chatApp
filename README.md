# Parliament SecureChat

A student prototype of a team chat. Not affiliated with or endorsed by any government institution.

## Overview

Real-time team chat with admin approval, built with React and FastAPI.

**Encryption:** direct-message text is end-to-end encrypted (ECDH P-256 and AES-GCM). Private keys stay in the browser.

**Limitations:** group messages are only obfuscated and files are unencrypted. History cannot be read on a new device or after clearing browser data. Users do not verify each other’s keys, so a malicious server could substitute one. Not for sensitive information.

## Tech Stack

| Layer      | Technology                                      |
|------------|-------------------------------------------------|
| Frontend   | React, Vite, Tailwind CSS, WebSocket |
| Backend    | FastAPI, SQLite, bcrypt, JWT, Uvicorn           |


## Project Structure

parliament-chat/
├── backend/
│   ├── main.py                       # FastAPI app — routes, WebSocket, DB logic
│   └── requirements.txt              # Python dependencies
├── frontend/
│   ├── public/
│   │   ├── favicon.svg
│   │   ├── icons.svg
│   │   └── parliament-logo.png
│   ├── src/
│   │   ├── components/
│   │   │   ├── AdminDashboard.jsx    # Admin user management panel
│   │   │   ├── ChatRoom.jsx          # Main chat interface
│   │   │   ├── InactivityWarning.jsx # Auto-logout countdown modal
│   │   │   ├── LoginScreen.jsx
│   │   │   └── RegisterScreen.jsx
│   │   ├── crypto/
│   │   │   └── e2e.js                # ECDH key setup (direct messages)
│   │   ├── hooks/
│   │   │   ├── useAuth.js            # Authentication state and token management
│   │   │   ├── useInactivity.js      # Inactivity timer logic
│   │   │   └── useWebSocket.js       # WebSocket connection and message handling
│   │   ├── utils/
│   │   │   └── validation.js         # Input validation rules
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── eslint.config.js
|
└── README.md
```

## Setup

**Backend**

```bash
cd backend
pip install fastapi uvicorn cryptography python-multipart websockets bcrypt "python-jose[cryptography]"
python -m uvicorn main:app --reload
```

**Frontend**

```bash
cd frontend
pnpm install
pnpm run dev
```

The frontend runs on `http://localhost:5173` and the backend on `http://localhost:8000`.

**Environment variables (backend)**

```
SECRET_KEY=a-long-random-string
ADMIN_EMAIL=you@example.com
ADMIN_PASSWORD=choose-a-strong-one
ALLOWED_ORIGINS=http://localhost:5173
```

Set these in your shell or hosting dashboard. The frontend reads `VITE_API_URL`.

---

## Features

- Auto logout after 2 minutes of inactivity
- Admin approval required before any account gains access
- Group channel, private DMs, and personal notes (chat with yourself)
- Edit and delete messages
- Dark and light mode
- Responsive layout for mobile, tablet, and desktop
- Admin dashboard with full activity log

---

## User Roles

| Role      | Access                                   |
|-----------|------------------------------------------|
| pending   | Registered, awaiting admin approval      |
| member    | Full chat access                         |
| admin     | User management and activity dashboard   |
| suspended | Blocked from the platform                |

---

## Validation Rules

| Field    | Rule                                                      |
|----------|-----------------------------------------------------------|
| Username | 2–20 characters, letters/numbers/underscore only          |
| Email    | Valid format with domain                                  |
| Phone    | 7–15 digits, international format                        |
| Password | Min 8 chars, requires uppercase, lowercase, number, and special character |

---

## Author

Akotet Shimelis — [github.com/akotet27](https://github.com/akotet27)

