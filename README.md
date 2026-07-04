# ChatApp Backend

Backend service for a real-time chat application inspired by Zalo. This API handles authentication, user profiles, friendships, direct/group conversations, messages, notifications, file uploads, chatbot messages, conversation summaries, and real-time events through Socket.IO.

## Features

- User registration with email OTP verification
- Login/logout with JWT access token and refresh token cookie
- Forgot password flow using email OTP
- User profile update and avatar upload
- Friend request workflow: send, accept, reject, cancel, unfriend
- Direct conversation creation after accepting friend request
- Group conversation management
  - Create group
  - Update group name/avatar
  - Add/remove members
  - Transfer group owner
  - Leave group
  - Disband group
- Message management
  - Send text, image, video, audio, file, mixed messages
  - Upload attachments to Cloudinary
  - Reply to message
  - Delete or revoke message
  - React to message
  - Search messages in a conversation
  - Get shared media/files in a conversation
- Pin/unpin messages in conversations
- Notification system with unread count
- Real-time chat events using Socket.IO
- Gemini AI integration for:
  - Chatbot replies
  - Conversation summaries
  - Message content moderation
- Health check endpoint for deployment platforms

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB with Mongoose
- **Realtime:** Socket.IO
- **Authentication:** JSON Web Token (JWT)
- **Password hashing:** bcryptjs
- **File upload:** Multer + Cloudinary
- **Email:** Nodemailer with Gmail SMTP
- **AI:** Google Gemini API
- **Optional storage services:** AWS S3 and DynamoDB helpers

## Project Structure

```txt
ChatApp_BE/
├── app.js
├── server.js
├── package.json
├── config/
│   ├── aws.js
│   ├── database.js
│   └── index.js
├── middlewares/
│   ├── auth.middleware.js
│   ├── error.middleware.js
│   └── upload.middleware.js
├── models/
│   ├── conversation.model.js
│   ├── friendship.model.js
│   ├── message.model.js
│   ├── notification.model.js
│   └── user.model.js
├── modules/
│   ├── auth/
│   ├── conversation/
│   ├── friendship/
│   ├── message/
│   ├── notification/
│   └── user/
├── routes/
│   └── index.js
├── services/
│   ├── cloudinary.service.js
│   ├── dynamo.service.js
│   ├── mail.service.js
│   └── s3.service.js
├── sockets/
│   └── index.js
├── templates/
│   └── emailTemplates.js
└── utils/
    ├── AppError.js
    ├── GeminiAI.js
    └── response.js
```

## Getting Started

### Prerequisites

Install the following before running the project:

- Node.js 18+
- npm
- MongoDB database connection string
- Gmail account/app password for sending OTP emails
- Cloudinary account for image/file upload
- Gemini API key for chatbot, summary, and moderation features

### Installation

```bash
git clone https://github.com/duy1606/ChatApp_BE.git
cd ChatApp_BE
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
PORT=5000

# MongoDB
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net
DB_NAME=chat_app

# JWT
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret

# Email - Gmail SMTP
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_gmail_app_password

# Cloudinary
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Gemini AI
GEMINI_API_KEY=your_gemini_api_key
CHATBOT_USER_ID=your_bot_user_id_in_mongodb

# Optional AWS helpers
AWS_ACCESS_KEY=your_aws_access_key
AWS_SECRET_KEY=your_aws_secret_key
AWS_REGION=ap-southeast-1
AWS_BUCKET=your_bucket_name
```

### Run Development Server

```bash
npm run dev
```

### Run Production Server

```bash
npm start
```

The server listens on:

```txt
http://localhost:<PORT>
```

Example:

```txt
http://localhost:5000
```

## Health Check

```http
GET /health
```

Example response:

```json
{
  "status": "ok"
}
```

This endpoint can be used as a health check path when deploying to Render, Railway, VPS, Docker, or another hosting platform.

## API Base URL

All main REST APIs are mounted under:

```txt
/api
```

Example:

```txt
POST /api/auth/login
GET /api/conversation/getByUserId
POST /api/message/send
```

## Authentication

Protected endpoints require an access token in the `Authorization` header:

```http
Authorization: Bearer <accessToken>
```

The login endpoint also sets a `refreshToken` cookie.

## API Response Format

Many endpoints use this response shape:

```json
{
  "code": 1000,
  "result": {}
}
```

Some endpoints also return:

```json
{
  "message": "Success message",
  "data": {}
}
```

## Main API Endpoints

### Root

| Method | Endpoint | Auth | Description |
|---|---|---:|---|
| GET | `/api` | No | Check API status |
| GET | `/health` | No | Health check |

### Auth

| Method | Endpoint | Auth | Description |
|---|---|---:|---|
| GET | `/api/auth` | No | Check auth API |
| POST | `/api/auth/login` | No | Login with email and password |
| POST | `/api/auth/logout` | Yes | Logout current user |

#### Login Body

```json
{
  "email": "user@example.com",
  "password": "your_password"
}
```

### User

| Method | Endpoint | Auth | Description |
|---|---|---:|---|
| POST | `/api/user/register` | No | Register new account and send OTP email |
| POST | `/api/user/verify-email` | No | Verify email OTP |
| POST | `/api/user/resend-otp` | No | Resend email OTP |
| POST | `/api/user/forgot-password` | No | Send forgot password OTP |
| POST | `/api/user/verify-forgot-password-otp` | No | Verify forgot password OTP and send new password |
| GET | `/api/user` | No | Get all users |
| GET | `/api/user/search?phone=<phone>` | Yes | Search user by phone |
| GET | `/api/user/:id` | No | Get user by ID |
| PUT | `/api/user/:id` | Yes | Update user profile |
| PATCH | `/api/user/change-password` | Yes | Change password |
| POST | `/api/user/upload-avatar` | Yes | Upload user avatar |

#### Register Body

```json
{
  "fullName": "Nguyen Van A",
  "email": "user@example.com",
  "password": "your_password",
  "phone": "0900000000"
}
```

#### Upload Avatar

Use `multipart/form-data` with field name:

```txt
avatar
```

### Friendship

| Method | Endpoint | Auth | Description |
|---|---|---:|---|
| POST | `/api/friendship/request` | Yes | Send friend request by user ID |
| POST | `/api/friendship/request-by-phone` | Yes | Send friend request by phone number |
| POST | `/api/friendship/accept` | Yes | Accept friend request |
| POST | `/api/friendship/reject` | Yes | Reject friend request |
| POST | `/api/friendship/cancel` | Yes | Cancel sent friend request |
| DELETE | `/api/friendship/unfriend/:friendId` | Yes | Unfriend a user |
| GET | `/api/friendship/friends` | Yes | Get friend list |
| GET | `/api/friendship/pending` | Yes | Get pending friend requests |
| GET | `/api/friendship/status/:userId` | Yes | Get relationship status with a user |

### Conversation

| Method | Endpoint | Auth | Description |
|---|---|---:|---|
| GET | `/api/conversation/getByUserId` | Yes | Get conversations of current user |
| POST | `/api/conversation/group` | Yes | Create group conversation |
| PATCH | `/api/conversation/group/:conversationId` | Yes | Update group name/avatar |
| DELETE | `/api/conversation/:conversationId/clear` | Yes | Clear conversation for current user |
| GET | `/api/conversation/:conversationId/members` | Yes | Get group members |
| POST | `/api/conversation/:conversationId/members` | Yes | Add members to group |
| DELETE | `/api/conversation/:conversationId/members/:memberId` | Yes | Remove member from group |
| PATCH | `/api/conversation/:conversationId/owner` | Yes | Assign new group owner |
| DELETE | `/api/conversation/:conversationId/leave` | Yes | Leave group |
| DELETE | `/api/conversation/:conversationId/disband` | Yes | Disband group |
| POST | `/api/conversation/pin` | Yes | Pin message |
| DELETE | `/api/conversation/pin` | Yes | Unpin message |
| GET | `/api/conversation/pinned/:conversationId` | Yes | Get pinned messages |

#### Create Group Body

```json
{
  "name": "My Group",
  "avatarUrl": "https://example.com/avatar.png",
  "memberIds": ["userId1", "userId2"]
}
```

### Message

| Method | Endpoint | Auth | Description |
|---|---|---:|---|
| POST | `/api/message/send` | Yes | Send message with optional files |
| GET | `/api/message/conversation/:conversationId` | Yes | Get messages by conversation |
| DELETE | `/api/message/delete` | Yes | Soft delete message |
| DELETE | `/api/message/revoke` | Yes | Revoke message |
| POST | `/api/message/chatbot` | Yes | Send message to chatbot |
| POST | `/api/message/reaction` | Yes | React/unreact to a message |
| GET | `/api/message/:conversationId/search` | Yes | Search text messages in a conversation |
| GET | `/api/message/:conversationId/media` | Yes | Get media/files in a conversation |
| POST | `/api/message/conversation/summary` | Yes | Summarize conversation content with Gemini |

#### Send Text Message Body

```json
{
  "conversationId": "conversation_id",
  "content": "Hello",
  "type": "text",
  "replyToMessageId": null
}
```

#### Send Message With Files

Use `multipart/form-data` with field name:

```txt
files
```

The endpoint accepts up to 10 files.

### Notification

| Method | Endpoint | Auth | Description |
|---|---|---:|---|
| GET | `/api/notification` | Yes | Get notification list |
| GET | `/api/notification/unread-count` | Yes | Get unread notification count |
| PATCH | `/api/notification/:id/read` | Yes | Mark one notification as read |
| PATCH | `/api/notification/read-all` | Yes | Mark all notifications as read |

## Socket.IO Events

Socket.IO is initialized in `server.js` and configured with CORS enabled.

### Client Emits

| Event | Payload | Description |
|---|---|---|
| `join` | `userId` | Join personal user room and group rooms |
| `join_conversation` | `conversationId` | Join conversation room |
| `leave_conversation` | `conversationId` | Leave conversation room |
| `send_message` | `{ userId, toUserId, message, type }` | Send direct realtime message event |
| `send_group_message` | `{ groupId, userId, message }` | Send group realtime message event |
| `recall_message` | `{ type, toUserId, groupId, messageId, conversationId }` | Broadcast recalled message event |
| `delete_message` | `{ toUserId, messageId }` | Broadcast deleted message event |
| `react_message` | `{ type, toUserId, groupId, userId, message }` | Broadcast reaction event |
| `pin_message` | `{ type, toUserId, groupId, userId, message }` | Broadcast pin event |
| `unpin_message` | `{ type, toUserId, groupId, userId, message }` | Broadcast unpin event |
| `disband_group` | `{ conversationId, userId, groupName }` | Broadcast group disband event |

### Server Emits

| Event | Description |
|---|---|
| `receive_message` | Receive direct message event |
| `receive_group_message` | Receive group message event |
| `message_recalled` | Message was recalled |
| `message_deleted` | Message was deleted |
| `message_reacted` | Message reaction changed |
| `message_pinned` | Message was pinned |
| `message_unpinned` | Message was unpinned |
| `notification:new` | New notification |
| `notification:badge` | Updated unread notification count |
| `added_to_group` | Current user was added to a group |
| `removed_from_group` | Current user was removed from a group |
| `group_disbanded` | Group was disbanded |
| `new_conversation` | New direct conversation after accepting friend request |

## Message Types

Supported message types:

```txt
text, image, video, file, audio, system, sticker, mixed
```

Supported attachment types:

```txt
image, video, file, audio
```

## Database Models

### User

Stores account information, email verification OTP, profile data, online status, refresh token, privacy settings, and normalized name fields for sorting/searching.

### Friendship

Stores friend relationship between two users with statuses:

```txt
pending, accepted, rejected, blocked
```

### Conversation

Stores direct, group, and bot conversations with members, roles, last message info, pinned messages, and soft delete state.

Conversation types:

```txt
direct, group, bot
```

Member roles:

```txt
owner, admin, member
```

### Message

Stores message content, attachments, reply target, reactions, seen users, delete/revoke flags, and status.

### Notification

Stores user notifications for friend requests, messages, group invites, and system events.

Notification types:

```txt
friend_request, message, group_invite, system
```

## Deployment Notes

- Set all required environment variables on your hosting platform.
- Use `npm start` for production.
- Use `/health` as the health check path.
- Make sure MongoDB allows connection from the deployed server.
- Gmail SMTP requires an app password if 2-step verification is enabled.
- In production, configure CORS to allow only trusted frontend domains.
- In production over HTTPS, consider setting auth cookies with `secure: true`.

## Available Scripts

```bash
npm run dev
```

Run with Nodemon for development.

```bash
npm start
```

Run with Node.js for production.

```bash
npm test
```

Currently no test suite is configured.

## Notes for Frontend Integration

- Save `accessToken` after login and send it in the `Authorization` header.
- Use `multipart/form-data` for avatar and message file uploads.
- For Socket.IO, call `join` with the current user ID after connecting.
- Join a conversation room with `join_conversation` when opening a chat screen.
- Use REST API to persist data, and Socket.IO events to update UI in real time.

## License

ISC
