# Micro-Services Main

## Project Overview

This project is a Node.js microservices-based ride-sharing system with a gateway, user management, captain management, and ride service. It uses Express for HTTP APIs, MongoDB/Mongoose for data persistence, JWT for authentication, and RabbitMQ for event-driven communication.

## Architecture

- `gateway/`: API gateway that proxies requests to service-specific endpoints.
- `user/`: User service that manages registration, login, logout, profile retrieval, and ride acceptance notifications.
- `captain/`: Captain service that manages captain registration, login, availability toggling, and new ride polling.
- `ride/`: Ride service that handles ride creation and ride acceptance by captains.

## Key Features

- Decoupled microservices architecture with separate domain services
- JWT-based authentication and authorization for users and captains
- Token blacklisting for logout and session invalidation
- RabbitMQ event queue for ride creation and acceptance notifications
- Express HTTP proxy gateway for centralized routing and service aggregation

## Technologies

- Node.js
- Express
- MongoDB / Mongoose
- RabbitMQ / amqplib
- JSON Web Tokens (JWT)
- bcrypt
- axios
- express-http-proxy

## Service Ports

- Gateway: `3000`
- User service: `3001`
- Captain service: `3002`
- Ride service: `3003`

## Environment Variables

Each service uses a `.env` file with the following configuration values:

### Common
- `MONGO_URL`: MongoDB connection string
- `JWT_SECRET`: Secret for signing JWT tokens
- `RABBIT_URL`: RabbitMQ connection URL

### Ride service only
- `BASE_URL`: Base URL for user/captain profile validation, typically `http://localhost:3000`

## Running the Services

1. Install dependencies for each service:

```bash
cd user
npm install
cd ../captain
npm install
cd ../ride
npm install
cd ../gateway
npm install
```

2. Create `.env` files in `user`, `captain`, and `ride` directories.
3. Set `MONGO_URL`, `JWT_SECRET`, `RABBIT_URL`, and `BASE_URL` (ride only).
4. Start each service:

```bash
cd user
node server.js
```

```bash
cd captain
node server.js
```

```bash
cd ride
node server.js
```

```bash
cd gateway
node app.js
```

## API Endpoints

### Gateway
- `POST /user/register` - Register user
- `POST /user/login` - User login
- `GET /user/logout` - User logout
- `GET /user/profile` - User profile
- `GET /user/accepted-ride` - Wait for accepted ride event
- `POST /captain/register` - Register captain
- `POST /captain/login` - Captain login
- `GET /captain/logout` - Captain logout
- `GET /captain/profile` - Captain profile
- `PATCH /captain/toggle-availability` - Toggle captain availability
- `GET /captain/new-ride` - Poll for new ride requests
- `POST /ride/create-ride` - Create a ride request
- `PUT /ride/accept-ride?rideId=<id>` - Captain accepts a ride

## Notes

- The gateway is a simple reverse proxy using `express-http-proxy`.
- Ride creation publishes a `new-ride` message to RabbitMQ.
- Ride acceptance publishes a `ride-accepted` message to RabbitMQ.
- The user and captain services each use MongoDB for persistence and `blacklisttoken` tracking to invalidate tokens.
