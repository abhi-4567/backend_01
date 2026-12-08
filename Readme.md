<div align="center">

# VideoNet — Video Sharing Backend

**A REST API for a video-sharing platform, built with Node.js, Express, and MongoDB.**

VideoNet provides the backend building blocks for user accounts, video management, channel subscriptions, and community interactions.

**Model:** [Open the Eraser data model](https://app.eraser.io/workspace/YtPqZ1VogxGy1jzIDkzj)

</div>

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [API reference](#api-reference)
- [Testing the API](#testing-the-api)
- [Security considerations](#security-considerations)
- [Possible improvements](#possible-improvements)

## Overview

**VideoNet** is a backend project for a video-sharing application. It focuses on the server-side functionality behind a platform where users can manage accounts, publish video content, subscribe to channels, and interact with content.

The codebase separates routing, request processing, business logic, and database operations. At present, the user and video route groups are mounted in the Express app; route modules for comments, likes, playlists, subscriptions, tweets, dashboard, and health check are also present but are not mounted yet.
## Features

### User accounts and authentication
- User registration and login workflows.
- Password hashing using bcrypt.
- JWT-based authentication and protected routes.
- User profile details, profile-image handling, password changes, and watch history.

### Video management
- Publish, retrieve, update, delete, and change the publication status of videos.
- Store video metadata such as titles, descriptions, and publication details.
- Upload video files and thumbnails through Multer to Cloudinary.

### Channel and community interactions
- Route modules are available for channel subscriptions, likes, comments, tweets, and playlists; these are not currently exposed by the app because their routers are not mounted.

### Backend foundations
- REST API routing with Express.
- MongoDB persistence through Mongoose models.
- Middleware for shared request processing, such as authentication and file uploads.
- Reusable helpers for asynchronous errors and API responses, where present.
- Environment-based configuration for database access and external services.

## Technology stack

| Technology | Purpose | Documentation |
|---|---|---|
| [Node.js](https://nodejs.org/) | JavaScript runtime | [Official site](https://nodejs.org/) |
| [Express.js](https://expressjs.com/) | HTTP server and routing | [Documentation](https://expressjs.com/) |
| [MongoDB](https://www.mongodb.com/) | Document database | [Documentation](https://www.mongodb.com/docs/) |
| [Mongoose](https://mongoosejs.com/) | MongoDB object modeling | [Documentation](https://mongoosejs.com/docs/) |
| [JSON Web Token](https://github.com/auth0/node-jsonwebtoken) | Token-based authentication | [Repository](https://github.com/auth0/node-jsonwebtoken) |
| [bcrypt](https://github.com/kelektiv/node.bcrypt.js) | Password hashing | [Repository](https://github.com/kelektiv/node.bcrypt.js) |
| [Multer](https://github.com/expressjs/multer) | Multipart file uploads | [Repository](https://github.com/expressjs/multer) |
| [Cloudinary](https://cloudinary.com/) | Cloud media storage | [Documentation](https://cloudinary.com/documentation) |
| [Postman](https://www.postman.com/) | API testing | [Website](https://www.postman.com/) |

See [`package.json`](https://github.com/abhi-4567/backend_01/blob/main/package.json) for the dependencies and available scripts.

## Architecture

```text
Client / Postman
       |
       v
Express application
       |
       v
Routes and middleware
       |
       v
Controllers
       |
       v
Mongoose models
       |
       v
MongoDB

Optional media-upload workflow:
Client -> Multer -> Cloudinary -> media URL / metadata
```

- **Routes** map HTTP methods and paths to handlers.
- **Middleware** handles shared request processing, such as authentication and uploads.
- **Controllers** coordinate request-specific application logic.
- **Models** define the structure of documents stored in MongoDB.
- **External services** such as Cloudinary can store uploaded media outside the database.

Explore the [VideoNet data model](https://app.eraser.io/workspace/YtPqZ1VogxGy1jzIDkzj) to see the high-level relationships between application entities.

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) and npm
- A MongoDB database using [MongoDB Atlas](https://www.mongodb.com/atlas) or [MongoDB Community Server](https://www.mongodb.com/try/download/community)
- A [Cloudinary](https://cloudinary.com/) account if you want to test media uploads
- [Postman](https://www.postman.com/) or another HTTP client

### 1. Clone the repository

```bash
git clone https://github.com/abhi-4567/backend_01.git
cd backend_01
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root with the variables used by the application:

```env
PORT=8000
CORS_ORIGIN=http://localhost:3000
MONGODB_URI=mongodb://127.0.0.1:27017

ACCESS_TOKEN_SECRET=replace_with_a_long_random_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=replace_with_a_different_long_random_secret
REFRESH_TOKEN_EXPIRY=10d

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

`MONGODB_URI` should be the MongoDB server/cluster URI without a database name; the application appends `/videotube`. Cloudinary credentials are needed for registration avatars and video uploads. `CORS_ORIGIN` should be the exact origin of your frontend.

**Security:** Never commit your real `.env` file, database credentials, JWT secrets, or Cloudinary API secret.

### 4. Start the server

```bash
npm run dev
```

The development script loads `.env` and starts the server on `http://localhost:8000` by default (or the port set in `PORT`).

## API reference

All routes below are prefixed with `http://localhost:8000/api/v1`. Requests to `/video` require authentication. User routes marked **Auth** require the access token provided at login, sent either as the `accessToken` cookie or an `Authorization: Bearer <token>` header.

### Users — `/users`

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/register` | Public | Register a user; multipart fields include required `avatar` and optional `coverImage`. |
| POST | `/login` | Public | Log in with `username` or `email` and `password`. |
| POST | `/refresh-token` | Public | Refresh the access token using the refresh-token cookie or request body. |
| POST | `/logout` | Auth | Log out and clear authentication cookies. |
| POST | `/change-password` | Auth | Change the current user's password. |
| GET | `/current-user` | Auth | Get the authenticated user's profile. |
| PATCH | `/update-account` | Auth | Update `fullName` and `email`. |
| PATCH | `/avatar` | Auth | Upload a new `avatar` image. |
| PATCH | `/cover-image` | Auth | Upload a new `coverImage`. |
| GET | `/c/:username` | Auth | Get a channel profile. |
| GET | `/history` | Auth | Get the authenticated user's watch history. |

### Videos — `/video`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | List published videos. Supports `limit`, `query`, `sortBy`, `sortType`, and `userId`; `page` is accepted but pagination is not currently applied. |
| POST | `/` | Publish a video using multipart fields `videoFile`, `thumbnail`, `title`, and `description`. |
| GET | `/:videoId` | Get a video by ID. |
| PATCH | `/:videoId` | Update video details and thumbnail. |
| DELETE | `/:videoId` | Delete a video. |
| PATCH | `/toggle/publish/:videoId` | Toggle a video's published status. |

> **Note:** API behavior is still under development. The routes listed above reflect the route wiring in the current app; other route modules need to be mounted in `src/app.js` before they can be called.

## Testing the API

Use [Postman](https://www.postman.com/) or another HTTP client to call the endpoints above. Import or create requests using `http://localhost:8000/api/v1` as the base URL, then use the actual port configured in `PORT`.

Suggested testing sequence:

1. Register a test user.
2. Log in and inspect the returned response, token, or cookies.
3. Send a request to a protected route with the required credentials.
4. Create or retrieve a video record.
5. Try invalid input and unauthenticated requests to review error handling.

Use test accounts and sample media. Avoid sharing real access tokens or private credentials in screenshots.

## Security considerations

- Store secrets in environment variables instead of hard-coding them.
- Hash passwords; never store them as plain text.
- Validate incoming data and enforce authorization for protected operations.
- Restrict CORS to trusted origins in production.
- Validate uploaded file types and sizes.
- Avoid logging tokens, secrets, or database connection strings.
- Use strong, separate secrets for access and refresh tokens if both are supported.

## What this project demonstrates

- Building REST APIs with Node.js and Express.
- Connecting API endpoints to MongoDB through Mongoose.
- Organizing code into routes, middleware, controllers, and models.
- Understanding authentication and authorization workflows.
- Modeling related entities such as users, videos, subscriptions, and comments.
- Integrating media upload workflows with an external storage service.
- Testing API behavior with an HTTP client.

## Possible improvements

These are ideas for future development, not claims about existing functionality:

- Document endpoints with [OpenAPI / Swagger](https://swagger.io/specification/).
- Add automated tests with [Jest](https://jestjs.io/) or [Vitest](https://vitest.dev/) and [Supertest](https://github.com/ladjs/supertest).
- Add request validation, rate limiting, and structured logging.
- Configure continuous integration and deployment.
- Publish a Postman collection with example requests and responses.

## Useful links

- **VideoNet repository:** [github.com/abhi-4567/backend_01](https://github.com/abhi-4567/backend_01)
- **Data model:** [Open the Eraser workspace](https://app.eraser.io/workspace/YtPqZ1VogxGy1jzIDkzj)
- **Node.js:** [nodejs.org](https://nodejs.org/)
- **Express:** [expressjs.com](https://expressjs.com/)
- **MongoDB:** [mongodb.com](https://www.mongodb.com/)
- **Mongoose:** [mongoosejs.com](https://mongoosejs.com/)
- **Cloudinary:** [cloudinary.com](https://cloudinary.com/)
- **Postman:** [postman.com](https://www.postman.com/)

This project was built with the help of the Chai aur Code platform.

---

<div align="center">

**VideoNet — a hands-on project for learning and practicing backend engineering.**

</div>
