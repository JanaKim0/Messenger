# Messenger

A messenger for private one-to-one chats, similar to WhatsApp. A new user registers, an administrator approves the account, and after that the user can find people and chat with them in real time. Each message shows whether it was sent, delivered or read.

## How to run

You need Java 17+ and Node.js 20+. PostgreSQL is optional, because the app uses the built-in H2 database by default.

Start the backend (port 8080):

```bash
cd backend
./mvnw spring-boot:run
```

On Windows use `mvnw.cmd` instead of `./mvnw`. On the first start an admin account is created: login admin, password admin123. To use PostgreSQL instead of H2, create a database called sitapp and add `-Dspring-boot.run.profiles=postgres`.

Start the frontend (port 4200):

```bash
cd frontend
npm install
npm start
```

Then open http://localhost:4200.

To try it: log in as admin, register a new user in another browser window, approve that user in the Admin section, then log in as the new user and start a chat.

## Architecture

The project has two parts: an Angular frontend and a Spring Boot backend.

Login uses JWT. The frontend sends the token with every request. A new account starts with the status PENDING and cannot log in until an admin approves it. There are two roles, USER and ADMIN, and admin pages are checked both on the server and in the frontend.

Messages are sent to the server through the REST API. The server then pushes them to the other user over WebSocket (STOMP). The token is also checked when the WebSocket connection opens.

The message status works like this: a message is "sent" when it is saved on the server, "delivered" when the other user is online, and "read" when the other user opens the chat. The sender's screen updates right away when the status changes.

The backend is split into layers: web (controllers), service (business logic), repository (database access), domain (entities) and security (JWT). Data is stored in H2 for development and PostgreSQL for a real setup.

This was a self-study project. I used Claude (AI) as a helper for learning and debugging.
