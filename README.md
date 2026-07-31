<div align="center">

# 💬 Chattingo

### A Modern Real-Time Chat Application

[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![WebSocket](https://img.shields.io/badge/WebSocket-STOMP-010101?style=for-the-badge&logo=socketdotio&logoColor=white)](https://stomp.github.io/)
[![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)

**Chattingo** is a full-stack, production-ready real-time messaging platform built with **Spring Boot** and **React**. It features instant messaging via **WebSockets**, secure **JWT authentication**, group chats, user profiles, and a responsive Material UI interface — demonstrating end-to-end full-stack engineering skills.

[Features](#-features) · [Architecture](#-architecture) · [Tech Stack](#-tech-stack) · [Getting Started](#-getting-started) · [API Reference](#-api-reference) · [Contributing](CONTRIBUTING.md)

---

</div>

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **Secure Authentication** | JWT-based signup/signin with BCrypt password hashing and stateless session management |
| 💬 **Real-Time Messaging** | Instant message delivery via STOMP over WebSocket with SockJS fallback |
| 👥 **Group Chats** | Create groups, add/remove members, and assign admin roles |
| 🗨️ **Direct Messages** | One-on-one private conversations between users |
| 🔍 **User Search** | Search and discover other users by name or email |
| 👤 **User Profiles** | View and update profile information and avatar |
| 📊 **Status / Stories** | View and share ephemeral status updates with progress indicators |
| 🗑️ **Message Management** | Delete individual messages from conversations |
| 🔄 **Auto-scroll** | Chat view automatically scrolls to the latest message |
| 📱 **Responsive Design** | Optimized layout for desktop and tablet screens |

---

## 🏗️ Architecture

### High-Level System Design

```
┌──────────────────────────────────────────────────────────────────────┐
│                         CLIENT (Browser)                             │
│                                                                      │
│   ┌────────────────────────────────────────────────────────────┐     │
│   │                    React 18 + Redux                        │     │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐  │     │
│   │  │  Auth    │  │  Chat    │  │ Message  │  │  Status   │  │     │
│   │  │  Module  │  │  Module  │  │  Module  │  │  Module   │  │     │
│   │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └───────────┘  │     │
│   │       │              │              │                       │     │
│   │       ▼              ▼              ▼                       │     │
│   │  ┌─────────────────────────────────────────────────────┐   │     │
│   │  │         Redux Store (Auth + Chat + Message)         │   │     │
│   │  └──────────────────────┬──────────────────────────────┘   │     │
│   └─────────────────────────┼──────────────────────────────────┘     │
│                             │                                        │
│              ┌──────────────┴──────────────┐                        │
│              │                             │                        │
│         HTTP REST API              WebSocket (STOMP)                │
│         (Axios/Fetch)              (SockJS Client)                  │
└──────────┬─────────────────────────────┬────────────────────────────┘
           │                             │
           ▼                             ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     SERVER (Spring Boot 3.3)                         │
│                                                                      │
│   ┌────────────────────────┐    ┌────────────────────────────┐      │
│   │    Security Layer      │    │    WebSocket Broker         │      │
│   │  ┌──────────────────┐  │    │  ┌──────────────────────┐  │      │
│   │  │  JWT Validator   │  │    │  │  STOMP Endpoints     │  │      │
│   │  │  (Filter Chain)  │  │    │  │  /ws (SockJS)        │  │      │
│   │  └──────────────────┘  │    │  │  /app → /group,/user │  │      │
│   │  ┌──────────────────┐  │    │  └──────────────────────┘  │      │
│   │  │  BCrypt Encoder  │  │    └────────────────────────────┘      │
│   │  └──────────────────┘  │                                        │
│   └────────────────────────┘                                        │
│                                                                      │
│   ┌─────────────────────── REST Controllers ──────────────────────┐ │
│   │  AuthController  │ ChatController │ MessageController │ User  │ │
│   │  /auth/signup    │ /api/chats     │ /api/messages     │ Ctrl  │ │
│   │  /auth/signin    │ /single,/group │ /create, /{id}    │       │ │
│   └──────────────────┴────────────────┴───────────────────┴───────┘ │
│                              │                                       │
│                              ▼                                       │
│   ┌─────────── Service Layer ──────────┐                            │
│   │  UserService │ ChatService │ MsgSvc │                            │
│   └──────────────┴─────────────┴────────┘                            │
│                              │                                       │
│                              ▼                                       │
│   ┌──────── JPA Repository Layer ───────┐                           │
│   │  UserRepo  │  ChatRepo  │  MsgRepo  │                           │
│   └────────────┴────────────┴───────────┘                            │
│                              │                                       │
└──────────────────────────────┼───────────────────────────────────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   MySQL 8 Database  │
                    │   chattingo_db      │
                    │                     │
                    │  ┌─────┐ ┌───────┐  │
                    │  │User │ │ Chat  │  │
                    │  └─────┘ └───────┘  │
                    │  ┌─────────┐        │
                    │  │ Message │        │
                    │  └─────────┘        │
                    └─────────────────────┘
```

### Authentication Flow

```
  Client                        Server                       Database
    │                              │                             │
    │  POST /auth/signup           │                             │
    │  {name, email, password}     │                             │
    │─────────────────────────────►│                             │
    │                              │  Check duplicate email      │
    │                              │────────────────────────────►│
    │                              │◄────────────────────────────│
    │                              │                             │
    │                              │  BCrypt hash password       │
    │                              │  Save user                  │
    │                              │────────────────────────────►│
    │                              │                             │
    │                              │  Generate JWT token         │
    │  {jwt, isAuth: true}         │                             │
    │◄─────────────────────────────│                             │
    │                              │                             │
    │  Subsequent API requests     │                             │
    │  Header: Authorization: jwt  │                             │
    │─────────────────────────────►│                             │
    │                              │  JwtValidator filter        │
    │                              │  validates token            │
    │                              │  sets SecurityContext       │
    │  Response                    │                             │
    │◄─────────────────────────────│                             │
```

### Real-Time Messaging Flow

```
  Sender                     WebSocket Broker                 Receiver
    │                              │                             │
    │  CONNECT /ws (SockJS)        │                             │
    │─────────────────────────────►│                             │
    │  CONNECTED                   │         CONNECT /ws         │
    │◄─────────────────────────────│◄────────────────────────────│
    │                              │         CONNECTED           │
    │                              │────────────────────────────►│
    │                              │                             │
    │  SUBSCRIBE /group/{chatId}   │  SUBSCRIBE /group/{chatId}  │
    │─────────────────────────────►│◄────────────────────────────│
    │                              │                             │
    │  SEND /app/message           │                             │
    │  {content, chatId}           │                             │
    │─────────────────────────────►│                             │
    │                              │  Broadcast to /group/{id}   │
    │                              │────────────────────────────►│
    │                              │                             │
    │  MESSAGE (echo back)         │         MESSAGE             │
    │◄─────────────────────────────│────────────────────────────►│
```

---

## 🛠️ Tech Stack

### Backend

| Technology | Purpose |
|---|---|
| **Spring Boot 3.3** | Application framework & dependency injection |
| **Spring Security** | Authentication, authorization, filter chain |
| **Spring WebSocket** | STOMP messaging broker over SockJS |
| **Spring Data JPA** | ORM & database abstraction layer |
| **JJWT 0.11** | JSON Web Token generation & validation |
| **MySQL 8** | Relational database for persistent storage |
| **BCrypt** | Industry-standard password hashing |
| **Maven** | Build automation & dependency management |
| **Java 17** | LTS runtime with modern language features |

### Frontend

| Technology | Purpose |
|---|---|
| **React 18** | Component-based UI framework |
| **Redux + Redux Thunk** | Global state management with async actions |
| **React Router v6** | Client-side routing & navigation |
| **Material UI (MUI) v5** | Pre-built UI component library |
| **STOMP.js + SockJS** | WebSocket client for real-time messaging |
| **React Icons** | Scalable vector icon set |
| **TailwindCSS 3** | Utility-first CSS framework |

---

## 📁 Project Structure

```
chattingo/
├── backend/                          # Spring Boot API Server
│   ├── src/main/java/com/chattingo/
│   │   ├── ChattingoApplication.java    # Entry point
│   │   ├── Controller/
│   │   │   ├── AuthController.java      # Signup & Signin endpoints
│   │   │   ├── ChatController.java      # Chat CRUD operations
│   │   │   ├── MessageController.java   # Message CRUD operations
│   │   │   ├── UserController.java      # User profile & search
│   │   │   ├── RealTimeChat.java        # WebSocket message handler
│   │   │   └── HomeController.java      # Health check endpoint
│   │   ├── Model/
│   │   │   ├── User.java               # User entity (JPA)
│   │   │   ├── Chat.java               # Chat entity (1:1 & groups)
│   │   │   └── Message.java            # Message entity
│   │   ├── Service/                     # Business logic interfaces
│   │   ├── ServiceImpl/                 # Service implementations
│   │   ├── Repository/                  # Spring Data JPA repos
│   │   ├── Payload/                     # Request/Response DTOs
│   │   ├── Exception/                   # Custom exception handlers
│   │   └── config/
│   │       ├── AppConfig.java           # Security & CORS config
│   │       ├── WebSocketConfig.java     # STOMP broker config
│   │       ├── TokenProvider.java       # JWT generation
│   │       ├── JwtValidator.java        # JWT filter
│   │       └── CustomUserService.java   # UserDetailsService
│   └── src/main/resources/
│       └── application.properties       # App configuration
│
├── frontend/                         # React SPA
│   ├── src/
│   │   ├── App.js                       # Route definitions
│   │   ├── Components/
│   │   │   ├── HomePage.jsx             # Main chat interface
│   │   │   ├── Register/               # Signin & Signup forms
│   │   │   ├── ChatCard/               # Chat list item component
│   │   │   ├── MessageCard/            # Message bubble component
│   │   │   ├── Group/                  # Group creation flow
│   │   │   ├── Profile/               # User profile panel
│   │   │   ├── Status/                # Status/Stories feature
│   │   │   └── HomeComponents/        # Sidebar sub-components
│   │   ├── Redux/
│   │   │   ├── Auth/                  # Auth actions & reducer
│   │   │   ├── Chat/                  # Chat actions & reducer
│   │   │   ├── Message/               # Message actions & reducer
│   │   │   └── store.jsx              # Redux store configuration
│   │   └── config/
│   │       └── api.js                 # API base URL config
│   └── package.json
│
├── CONTRIBUTING.md                   # Contribution guidelines
└── README.md                         # ← You are here
```

---

## 🚀 Getting Started

### Prerequisites

| Requirement | Version |
|---|---|
| **Java JDK** | 17 or higher |
| **Node.js** | 16 or higher |
| **npm** | 8 or higher |
| **MySQL** | 8.0 or higher |

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/chattingo.git
cd chattingo/chat-app
```

### 2. Database Setup

Ensure MySQL is running and create the database (the app can auto-create it, but you can also do it manually):

```sql
CREATE DATABASE IF NOT EXISTS chattingo_db;
```

### 3. Backend Setup

```bash
cd backend

# Create environment file
cp .env.example .env
# Edit .env with your MySQL credentials and JWT secret

# Install dependencies & build
./mvnw clean install -DskipTests

# Run the server (starts on port 8080)
./mvnw spring-boot:run
```

**Environment Variables** (configured in `backend/.env`):

| Variable | Description | Default |
|---|---|---|
| `SPRING_DATASOURCE_URL` | MySQL JDBC connection string | `jdbc:mysql://localhost:3306/chattingo_db` |
| `SPRING_DATASOURCE_USERNAME` | Database username | `root` |
| `SPRING_DATASOURCE_PASSWORD` | Database password | *(empty)* |
| `JWT_SECRET` | Secret key for signing JWT tokens | `change-me-in-prod` |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins | `http://localhost:3000` |

### 4. Frontend Setup

```bash
cd frontend

# Create environment file
cp .env.example .env
# Verify REACT_APP_API_URL points to your backend

# Install dependencies
npm install

# Start dev server (opens on port 3000)
npm start
```

**Environment Variables** (configured in `frontend/.env`):

| Variable | Description | Default |
|---|---|---|
| `REACT_APP_API_URL` | Backend API base URL | `http://localhost:8080` |

### 5. Open the App

Navigate to **http://localhost:3000** in your browser. Create an account and start chatting!

---

## 📡 API Reference

### Authentication

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `POST` | `/auth/signup` | Register a new user | ❌ |
| `POST` | `/auth/signin` | Login & receive JWT | ❌ |

### Users

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/api/users/profile` | Get current user profile | ✅ JWT |
| `GET` | `/api/users/{query}` | Search users by name/email | ✅ JWT |
| `PUT` | `/api/users/update` | Update user profile | ✅ JWT |

### Chats

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `POST` | `/api/chats/single` | Create a direct message chat | ✅ JWT |
| `POST` | `/api/chats/group` | Create a group chat | ✅ JWT |
| `GET` | `/api/chats/{chatId}` | Get chat by ID | ✅ JWT |
| `GET` | `/api/chats/user` | Get all chats for current user | ✅ JWT |
| `PUT` | `/api/chats/{chatId}/add/{userId}` | Add user to group | ✅ JWT |
| `PUT` | `/api/chats/{chatId}/remove/{userId}` | Remove user from group | ✅ JWT |
| `DELETE` | `/api/chats/delete/{chatId}` | Delete a chat | ✅ JWT |

### Messages

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `POST` | `/api/messages/create` | Send a new message | ✅ JWT |
| `GET` | `/api/messages/{chatId}` | Get all messages in a chat | ✅ JWT |
| `DELETE` | `/api/messages/{messageId}` | Delete a message | ✅ JWT |

### WebSocket Endpoints

| Endpoint | Type | Description |
|---|---|---|
| `/ws` | SockJS | WebSocket connection endpoint |
| `/app/message` | SEND | Send a message to the broker |
| `/group/{chatId}` | SUBSCRIBE | Receive group chat messages |
| `/user/{chatId}` | SUBSCRIBE | Receive direct messages |

---

## 🗃️ Database Schema

```
┌──────────────────┐       ┌──────────────────────────┐
│      User        │       │          Chat            │
├──────────────────┤       ├──────────────────────────┤
│ id       (PK)   │       │ id          (PK)         │
│ name             │◄──────│ created_by  (FK → User)  │
│ email            │       │ chat_name                │
│ profile          │       │ chat_image               │
│ password (hash)  │       │ is_group                 │
└────────┬─────────┘       └─────────────┬────────────┘
         │                               │
         │  ┌────────────────────┐       │
         └──│  chat_users (M:M) │───────┘
            │  chat_admins(M:M) │
            └────────────────────┘
                                         │
                                         │
                      ┌──────────────────┴──────────┐
                      │          Message             │
                      ├─────────────────────────────┤
                      │ id          (PK)            │
                      │ content                     │
                      │ timestamp                   │
                      │ chat_id     (FK → Chat)     │
                      │ user_id     (FK → User)     │
                      └─────────────────────────────┘
```

---

## 🔒 Security Highlights

- **Stateless JWT sessions** — no server-side session storage; horizontally scalable
- **BCrypt password hashing** — industry-standard adaptive hashing algorithm
- **Filter-chain architecture** — custom `JwtValidator` filter intercepts every `/api/**` request
- **CORS policy** — configurable allowed origins via environment variables
- **CSRF disabled** — appropriate for stateless API-only backends

---

## 🧠 Key Engineering Decisions

| Decision | Rationale |
|---|---|
| **STOMP over SockJS** | SockJS provides automatic fallback to HTTP long-polling for browsers that don't support native WebSocket |
| **Redux for state** | Centralized store allows consistent state across Auth, Chat, and Message modules with async thunk actions |
| **JPA `ddl-auto=update`** | Schema auto-migration simplifies local development — should be changed to `validate` in production |
| **Configurable CORS** | Environment-variable-driven CORS allows seamless deployment to any domain without code changes |
| **Service/Repository pattern** | Clean separation of concerns; business logic lives in services, data access in repositories |

---

## 🤝 Contributing

Contributions are welcome! Please read the [CONTRIBUTING.md](CONTRIBUTING.md) guide for setup instructions, coding standards, and pull request guidelines.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**Built with ❤️ using Spring Boot + React**

*If you found this project useful, please consider giving it a ⭐*

</div>
