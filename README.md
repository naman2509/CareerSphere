# CareerSphere

A full-stack, LinkedIn-inspired social networking platform for career-related content. CareerSphere lets users build a professional profile, share posts, grow a network through connection requests, and discover other professionals — all wrapped in a clean, modern UI.

![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=node.js&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/State-Redux%20Toolkit-764ABC?logo=redux&logoColor=white)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Redux State](#redux-state)
- [Screens](#screens)
- [Conclusion](#conclusion)

## Overview

CareerSphere is a career-focused social network built as a full MERN-style application. It combines a Next.js frontend with an Express + MongoDB backend to deliver a LinkedIn-style experience: authenticated profiles, a post feed with likes and comments, a people-discovery page, and a connections management system — complete with resume generation and profile picture uploads.

## Features

- **Authentication** — JWT-based register/login flow with protected client-side routes.
- **Profile Management** — Editable profile with work experience, bio, skills, profile picture upload, and one-click résumé (PDF) generation/download.
- **Post Feed (Dashboard)** — Create posts (with image upload), like, comment, share, and delete — all in a real-time-feeling feed with a profile summary sidebar and "people you may know" suggestions.
- **Discover** — Searchable grid of all platform users with skeleton loading states and a one-click "Connect" action.
- **Connections** — Full connection lifecycle: send requests, view incoming requests, view sent requests, and accept/reject — organized into tabs with a stats overview.
- **Auth-aware Navigation** — A shared navbar that adapts based on login state, with quick links to Dashboard, Discover, and Connections.

## Tech Stack

**Frontend**
- [Next.js 16](https://nextjs.org/) (React 19)
- [Redux Toolkit](https://redux-toolkit.js.org/) + [React Redux](https://react-redux.js.org/) for state management
- [Axios](https://axios-http.com/) for API communication
- [Framer Motion](https://www.framer.com/motion/) for animations
- CSS Modules for scoped styling

**Backend**
- [Express 5](https://expressjs.com/)
- [Mongoose](https://mongoosejs.com/) (MongoDB ODM)
- [Multer](https://github.com/expressjs/multer) for file uploads (posts & profile pictures)
- [PDFKit](https://pdfkit.org/) / [pdf-creator-node](https://www.npmjs.com/package/pdf-creator-node) for resume generation
- [bcrypt](https://www.npmjs.com/package/bcrypt) for password hashing
- [dotenv](https://www.npmjs.com/package/dotenv) for environment configuration

**Database**
- MongoDB (via Mongoose models for Users, Profiles, Posts, Comments, Connections)

## Project Structure

```
CareerSphere/
├── backend/
│   ├── controllers/       # post.controller.js, user.controller.js
│   ├── models/            # users, profile, posts, comments, connections
│   ├── routes/            # post.routes.js, user.routes.js
│   ├── uploads/            # static uploads (profile pics, post images)
│   └── server.js
│
└── frontend/
    └── src/
        ├── config/redux/   # action/ + reducer/ for auth, post, profile
        ├── layout/UserLayout/  # auth-aware navbar
        └── pages/
            ├── dashboard/
            ├── discover/
            ├── view_profile/[username]/
            ├── my_connections/
            ├── login/
            └── index.jsx
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB instance (local or Atlas)

### Installation

```bash
# Clone the repository
git clone https://github.com/naman-c25/CareerSphere.git
cd CareerSphere

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### Running Locally

```bash
# Start the backend (from /backend) — runs on http://localhost:9090
npm run dev

# Start the frontend (from /frontend) — runs on http://localhost:3000
npm run dev
```

## Environment Variables

Create a `.env` file inside `backend/` with the following:

```env
PORT=9090
MONGO_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
```

## API Reference

Base URL: `http://localhost:9090`

### Auth & Users
| Method | Route | Description |
|---|---|---|
| POST | `/login` | Log in a user |
| POST | `/register` | Register a new user |
| POST | `/get_user_and_profile` | Fetch current user + profile |
| POST | `/user_update` | Update user details |
| POST | `/update_profile_data` | Update profile fields (bio, skills, experience) |
| POST | `/update_profile_picture` | Upload/update profile picture (multipart) |
| GET | `/users/get_all_users` | List all users |
| GET | `/user/get_profile_based_on_username?username=` | Get a user's public profile |
| GET | `/user/download_resume?id=` | Generate & download resume PDF |

### Connections
| Method | Route | Description |
|---|---|---|
| POST | `/user/send_connection_request` | Send a connection request |
| POST | `/user/get_connection_request` | Requests sent by current user |
| POST | `/user/user_connection_request` | Incoming connection requests |
| POST | `/user/accept_connection_request` | Accept or reject a request |

### Posts & Comments
| Method | Route | Description |
|---|---|---|
| GET | `/posts` | Fetch all posts |
| POST | `/post` | Create a post (multipart) |
| POST | `/delete_post` | Delete a post |
| POST | `/increment_post_like` | Like a post |
| POST | `/comment` | Add a comment |
| GET | `/get_comments?postId=` | Get comments for a post |
| DELETE | `/delete_comment` | Delete a comment |

## Redux State

| Slice | Responsibilities |
|---|---|
| `auth` | Login, register, logout |
| `post` | Get/create/delete posts, like, comment, fetch comments |
| `profile` | Get user/profile, update profile, list users, connection requests (send/accept/list), download resume, upload profile picture |

## Screens

- **Login / Register** — entry point for authentication
- **Dashboard** — profile card, post feed, people suggestions
- **Discover** — searchable user grid with connect actions
- **View Profile** — cover, editable details, work experience, resume download
- **My Connections** — incoming / accepted / sent tabs with stats

## Conclusion

CareerSphere demonstrates a complete, production-style social networking application built from the ground up with a modern JavaScript stack — Next.js on the frontend and Express/MongoDB on the backend, tied together with Redux Toolkit for predictable state management. It covers the core pillars of a professional network: identity (auth + profile), content (posts, likes, comments), and networking (discovery + connections), while also handling real-world concerns like file uploads and PDF generation. The project serves as a solid foundation that can be extended with features like messaging, notifications, job listings, or real-time updates.

## Author

**Naman Kumar Chaudhary** — [@naman-c25](https://github.com/naman-c25)
