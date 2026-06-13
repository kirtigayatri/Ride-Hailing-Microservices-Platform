# Ride Hailing Microservices Platform

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Services](#running-the-services)
- [API Endpoints](#api-endpoints)
- [Project Structure](#project-structure)
- [Technology Stack](#technology-stack)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Project Overview

This project is a Node.js microservices-based ride-sharing system with a gateway, user management, captain management, and ride service. It uses Express for HTTP APIs, MongoDB/Mongoose for data persistence, JWT for authentication, and RabbitMQ for event-driven communication.

## Architecture

The system follows a microservices architecture pattern with the following services:

- **Gateway** (`gateway/`): API gateway that proxies requests to service-specific endpoints. Acts as a single entry point for all client requests.
- **User Service** (`user/`): Manages user registration, login, logout, profile retrieval, and ride acceptance notifications.
- **Captain Service** (`captain/`): Manages captain (driver) registration, login, availability toggling, and new ride polling.
- **Ride Service** (`ride/`): Handles ride creation, ride acceptance by captains, and ride-related operations.

All services communicate asynchronously via RabbitMQ message queue for loose coupling.

## Key Features

- Decoupled microservices architecture with separate domain services
- JWT-based authentication and authorization for users and captains
- Token blacklisting for logout and session invalidation
- RabbitMQ event queue for ride creation and acceptance notifications
- Express HTTP proxy gateway for centralized routing and service aggregation
- MongoDB for persistent data storage
- Async communication between services via message queues

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Node.js** (v14.0.0 or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js)
- **MongoDB** (v4.0 or higher) - [Download](https://www.mongodb.com/try/download/community) or use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- **RabbitMQ** (v3.8 or higher) - [Download](https://www.rabbitmq.com/download.html)

### Quick Installation of Prerequisites (Windows using Chocolatey)

If you have Chocolatey installed:

```bash
choco install nodejs mongodb rabbitmq
```

### Using Docker (Alternative)

If you prefer Docker, you can run MongoDB and RabbitMQ in containers:

```bash
# MongoDB
docker run -d -p 27017:27017 --name mongodb mongo:latest

# RabbitMQ
docker run -d -p 5672:5672 -p 15672:15672 --name rabbitmq rabbitmq:3-management
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/kirtigayatri/Ride-Hailing-Microservices-Platform.git
cd Ride-Hailing-Microservices-Platform
```

### 2. Install Dependencies for All Services

Install dependencies for each microservice:

```bash
# User Service
cd user
npm install
cd ..

# Captain Service
cd captain
npm install
cd ..

# Ride Service
cd ride
npm install
cd ..

# Gateway Service
cd gateway
npm install
cd ..
```

Or use the quick installation script (if available):

```bash
for dir in user captain ride gateway; do cd $dir && npm install && cd ..; done
```

## Configuration

### 1. Create Environment Files

Create a `.env` file in each service directory with the following variables:

#### `user/.env`

```env
# Database Configuration
MONGO_URL=mongodb://localhost:27017/ride-hailing-user

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here_change_in_production

# RabbitMQ Configuration
RABBIT_URL=amqp://localhost:5672

# Server Port
PORT=3001
```

#### `captain/.env`

```env
# Database Configuration
MONGO_URL=mongodb://localhost:27017/ride-hailing-captain

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here_change_in_production

# RabbitMQ Configuration
RABBIT_URL=amqp://localhost:5672

# Server Port
PORT=3002
```

#### `ride/.env`

```env
# Database Configuration
MONGO_URL=mongodb://localhost:27017/ride-hailing-ride

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here_change_in_production

# RabbitMQ Configuration
RABBIT_URL=amqp://localhost:5672

# Base URL for User/Captain Service Validation
BASE_URL=http://localhost:3000

# Server Port
PORT=3003
```

#### `gateway/.env` (Optional)

```env
# Gateway Port
PORT=3000
```

### 2. Update MongoDB Connection String (if using MongoDB Atlas)

If using MongoDB Atlas instead of local MongoDB:

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a cluster and get your connection string
3. Update `MONGO_URL` in each `.env` file:

```env
MONGO_URL=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/database-name?retryWrites=true&w=majority
```

### 3. Update JWT_SECRET (Important for Production)

Replace `your_jwt_secret_key_here_change_in_production` with a strong, random secret:

```bash
# Generate a random secret in Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

## Project Structure

```
Ride-Hailing-Microservices-Platform/
├── user/                    # User Service
│   ├── controllers/         # Request handlers
│   ├── models/              # Mongoose schemas (User, BlacklistToken)
│   ├── routes/              # Express routes
│   ├── middleware/          # Auth middleware
│   ├── db/                  # Database connection
│   ├── service/             # RabbitMQ service
│   ├── app.js               # Express app setup
│   ├── server.js            # Server entry point
│   └── package.json
│
├── captain/                 # Captain Service (similar structure)
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── db/
│   ├── service/
│   ├── app.js
│   ├── server.js
│   └── package.json
│
├── ride/                    # Ride Service (similar structure)
│   ├── controller/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── db/
│   ├── service/
│   ├── app.js
│   ├── server.js
│   └── package.json
│
├── gateway/                 # API Gateway
│   ├── app.js               # Express app with proxy routes
│   └── package.json
│
└── README.md

```

## Technology Stack

| Technology | Purpose |
|-----------|---------|
| **Node.js** | Runtime environment |
| **Express** | Web framework |
| **MongoDB** | NoSQL database |
| **Mongoose** | MongoDB ODM |
| **RabbitMQ** | Message queue for async communication |
| **JWT** | Authentication tokens |
| **bcrypt** | Password hashing |
| **axios** | HTTP client |
| **express-http-proxy** | HTTP proxy middleware |

## Running the Services

### Prerequisites Check

Before starting the services, ensure:

1. **MongoDB is running**
   ```bash
   # For local MongoDB installation
   mongod
   
   # OR if using Docker
   docker run -d -p 27017:27017 --name mongodb mongo:latest
   ```

2. **RabbitMQ is running**
   ```bash
   # For local RabbitMQ installation
   # Windows: Start RabbitMQ from Services or use rabbitmq-server.bat
   
   # OR if using Docker
   docker run -d -p 5672:5672 -p 15672:15672 --name rabbitmq rabbitmq:3-management
   ```

3. **All `.env` files are created and configured** (as per Configuration section)

### Starting the Services

**Important**: Services must be started in a specific order. The gateway should be started last.

#### Option 1: Using Separate Terminals (Recommended for Development)

Open 4 separate terminal windows and run:

**Terminal 1 - User Service:**
```bash
cd user
node server.js
# You should see: "Server is running on port 3001"
```

**Terminal 2 - Captain Service:**
```bash
cd captain
node server.js
# You should see: "Server is running on port 3002"
```

**Terminal 3 - Ride Service:**
```bash
cd ride
node server.js
# You should see: "Server is running on port 3003"
```

**Terminal 4 - Gateway Service:**
```bash
cd gateway
node app.js
# You should see: "Gateway is running on port 3000"
```

#### Option 2: Using npm Scripts (if configured)

If you've added start scripts to package.json files:

```bash
# From each service directory
npm start
```

#### Option 3: Using Process Manager (pm2) - Production

Install pm2 globally:
```bash
npm install -g pm2
```

Create `ecosystem.config.js` in the root directory:
```javascript
module.exports = {
  apps: [
    {
      name: 'user-service',
      script: './user/server.js',
      env: {
        NODE_ENV: 'development'
      }
    },
    {
      name: 'captain-service',
      script: './captain/server.js',
      env: {
        NODE_ENV: 'development'
      }
    },
    {
      name: 'ride-service',
      script: './ride/server.js',
      env: {
        NODE_ENV: 'development'
      }
    },
    {
      name: 'gateway',
      script: './gateway/app.js',
      env: {
        NODE_ENV: 'development'
      }
    }
  ]
};
```

Then run:
```bash
pm2 start ecosystem.config.js
pm2 logs                      # View logs
pm2 stop all                  # Stop all services
pm2 delete all                # Remove from pm2
```

### Verifying Services are Running

Once all services are running, you can verify by accessing:

- **Gateway**: http://localhost:3000
- **User Service**: http://localhost:3001
- **Captain Service**: http://localhost:3002
- **Ride Service**: http://localhost:3003

### Testing the API

You can use **Postman**, **Insomnia**, or **curl** to test the API endpoints. Here are some example requests:

#### 1. Register User

```bash
curl -X POST http://localhost:3000/user/register \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }'
```

#### 2. Login User

```bash
curl -X POST http://localhost:3000/user/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

Save the returned token for subsequent requests.

#### 3. Register Captain

```bash
curl -X POST http://localhost:3000/captain/register \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Jane Smith",
    "email": "jane@example.com",
    "password": "password123"
  }'
```

#### 4. Create a Ride

```bash
curl -X POST http://localhost:3000/ride/create-ride \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_USER_TOKEN" \
  -d '{
    "pickupLocation": "123 Main St",
    "dropoffLocation": "456 Oak Ave",
    "fare": 25.50
  }'
```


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

## Communication Flow

### User Ride Creation Flow

1. User sends a ride creation request via the Gateway
2. Gateway proxies the request to the User Service
3. User Service creates a ride in the Ride Service
4. Ride Service publishes a "new-ride" event to RabbitMQ
5. Captain Service polls for new rides and receives the event from RabbitMQ

### Captain Ride Acceptance Flow

1. Captain accepts a ride request via the Gateway
2. Gateway proxies the request to the Ride Service
3. Ride Service publishes a "ride-accepted" event to RabbitMQ
4. User Service listens for "ride-accepted" events and notifies the user
5. User receives the acceptance notification via the "accepted-ride" endpoint

## Troubleshooting

### Common Issues and Solutions

#### 1. **MongoDB Connection Error**

**Error**: `Error: connect ECONNREFUSED 127.0.0.1:27017`

**Solution**:
- Ensure MongoDB is running: `mongod`
- Check MongoDB URL in `.env` file
- Verify MongoDB is accessible on the specified port
- For MongoDB Atlas, ensure your IP is whitelisted

#### 2. **RabbitMQ Connection Error**

**Error**: `Error: connect ECONNREFUSED 127.0.0.1:5672`

**Solution**:
- Ensure RabbitMQ is running
- Check RabbitMQ URL in `.env` file
- Verify RabbitMQ is accessible on the specified port
- If using RabbitMQ Docker: `docker ps` to check if container is running

#### 3. **Port Already in Use**

**Error**: `Error: listen EADDRINUSE :::3001`

**Solution**:
- Change the port in the `.env` file
- Or kill the process using the port:
  ```bash
  # Windows
  netstat -ano | findstr :3001
  taskkill /PID <PID> /F
  
  # Linux/Mac
  lsof -i :3001
  kill -9 <PID>
  ```

#### 4. **JWT Token Not Valid**

**Error**: `Invalid token or Token expired`

**Solution**:
- Ensure the same `JWT_SECRET` is used in all services
- Generate a new token by logging in again
- Check token expiration time in the code

#### 5. **CORS or Gateway Issues**

**Error**: `CORS policy: No 'Access-Control-Allow-Origin' header`

**Solution**:
- Ensure the Gateway is running and accessible
- Check that all services are accessible from the Gateway
- Verify the `BASE_URL` in the Ride Service `.env` is correct

#### 6. **Service Not Found**

**Error**: `Service not found` or `Cannot POST /endpoint`

**Solution**:
- Verify all services are running on their correct ports
- Check that all microservices are running
- Review the routing configuration in `gateway/app.js`
- Check service port numbers in `.env` files

### Debug Mode

To run services in debug mode for troubleshooting:

```bash
# Set NODE_ENV to development for detailed logging
set NODE_ENV=development  # Windows
export NODE_ENV=development  # Linux/Mac

# Then start the service
node server.js
```

## Performance Tips

- Use MongoDB connection pooling for better performance
- Consider implementing caching (Redis) for frequently accessed data
- Monitor RabbitMQ message queues to prevent bottlenecks
- Use indexes on frequently queried MongoDB fields
- Implement rate limiting on Gateway endpoints

## Security Considerations

- **Never commit `.env` files** to version control
- Use strong, random `JWT_SECRET` values
- Implement HTTPS/TLS in production
- Add request validation and sanitization
- Implement rate limiting to prevent abuse
- Use environment-specific configurations for different deployment environments
- Regularly update dependencies: `npm audit fix`

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/YourFeature`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/YourFeature`
5. Submit a Pull Request

Please ensure your code follows the project's style guidelines and include appropriate tests.

## License

This project is open-source and available under the MIT License. See the LICENSE file for more details.

## Support

For issues, questions, or suggestions:
- Open an issue on [GitHub Issues](https://github.com/kirtigayatri/Ride-Hailing-Microservices-Platform/issues)

## Acknowledgments

- Built with Node.js and Express.js
- Uses MongoDB for data persistence
- RabbitMQ for event-driven communication
- JWT for secure authentication
