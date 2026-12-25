# 🧭 Responsive Navbar & Auth Screens

A navigation bar that grew into a React front end with dark mode and account screens.

![React](https://img.shields.io/badge/React-18-61DAFB) ![Vite](https://img.shields.io/badge/Vite-5-646CFF) ![Tailwind](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4)

**[Live demo](https://s-kumar00.github.io/Navbar/)** (account features need a backend)

## Features

- Responsive navbar with mobile menu
- Light/dark mode saved in the browser
- Login and sign-up forms with client-side validation
- Google sign-in through Firebase
- Three-step password reset screen
- Profile dropdown with sign out and persisted login

**Tech:** React, Vite, React Router, Redux Toolkit, Tailwind CSS, Axios, Firebase

## Run locally

Create `.env` with `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_MESSAGING_SENDER_ID`,
`VITE_FIREBASE_APP_ID` and `VITE_ADMIN_EMAIL`, and set your project in `src/firebase.js`.

```bash
npm install
npm run dev
```

Account features expect an API with `/api/auth/*` routes at `http://localhost:8000`
(not included here).

## Status

Learning project. About, Contact, Shop, Cart and admin pages are placeholders, and the
protected `/shop` route does not render the Shop page yet.

Built by [Sikandar Kumar](https://github.com/s-kumar00).
