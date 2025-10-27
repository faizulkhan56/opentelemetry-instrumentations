# User Service with OpenTelemetry Instrumentation

A comprehensive Node.js microservice demonstrating **distributed tracing** and **observability** using OpenTelemetry, Grafana Tempo, and Winston logging.

## 📋 Table of Contents

- [Introduction](#introduction)
- [What is Distributed Tracing?](#what-is-distributed-tracing)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Key Components](#key-components)
- [Setup & Installation](#setup--installation)
- [API Endpoints](#api-endpoints)
- [Testing with Postman](#testing-with-postman)
- [Viewing Traces in Grafana](#viewing-traces-in-grafana)
- [Troubleshooting](#troubleshooting)

## 🎯 Introduction

This project demonstrates how to implement **observability** in a Node.js microservice using:

- **OpenTelemetry** for distributed tracing
- **Grafana Tempo** for trace storage
- **Grafana** for visualization
- **Winston** for structured logging with trace correlation
- **PostgreSQL** for data persistence
- **Redis** for caching

## 🔍 What is Distributed Tracing?

### Understanding Traces and Spans

**Tracing** is a method to monitor and track requests as they traverse through various services and systems in a distributed architecture.

#### What is a Trace?
A **trace** is a collection of spans that represents a complete workflow or transaction across services. It typically starts at an entry point (like an HTTP request) and follows the path of execution.

```
Client Request → API Gateway → Service A → Service B → Database
     ↓              ↓           ↓          ↓          ↓
   Trace ID: 1234567890abcdef (same for all spans)
```

#### What is a Span?
A **span** represents a single operation within a trace. Think of it as a timed operation or unit of work.

Each span includes:
- **Name**: A label for the operation (e.g., "createUser")
- **Start and end timestamps**: To calculate duration
- **SpanContext**: Contains unique identifiers (trace_id, span_id)
- **Parent span ID**: To form a hierarchy (spans can be nested)
- **Attributes**: Key-value pairs (e.g., http.method, db.statement)
- **Events**: Time-stamped logs during the span's execution
- **Status**: Success or error

### Why Use Tracing?

Tracing allows you to:
- See how requests propagate across services
- Measure performance (e.g., latency of each component)
- Identify bottlenecks, failures, and latency spikes
- Understand the sequence of operations across services
- Debug issues in production environments

## 🏗️ Architecture Overview

### System Components

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Node.js App   │    │   PostgreSQL    │    │     Redis       │
│                 │    │                 │    │                 │
│  - Express API  │◄──►│   - User Data   │    │   - Caching     │
│  - OpenTelemetry│    │   - Persistence │    │   - Sessions    │
│  - Winston Logs │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │
         ▼
┌─────────────────┐    ┌─────────────────┐
│  Grafana Tempo  │◄───│    Grafana      │
│                 │    │                 │
│  - Trace Storage│    │  - Visualization│
│  - Query API    │    │  - Dashboards   │
└─────────────────┘    └─────────────────┘
```

### Data Flow

1. **Client Request** → Node.js App
2. **App Processing** → Creates spans and logs
3. **Database Operations** → PostgreSQL
4. **Caching** → Redis
5. **Trace Export** → Grafana Tempo
6. **Visualization** → Grafana Dashboard

## 📁 Project Structure

```
user-service/
├── src/
│   ├── config/
│   │   ├── db.js              # PostgreSQL connection
│   │   ├── redis.js           # Redis connection
│   │   └── logger.js          # Winston logger with OpenTelemetry
│   ├── controller/
│   │   └── userController.js  # HTTP request handlers with tracing
│   ├── services/
│   │   └── userService.js     # Business logic with caching
│   ├── repositories/
│   │   └── userRepository.js  # Database operations
│   ├── routes/
│   │   └── userRoutes.js      # API route definitions
│   ├── middlewares/
│   │   ├── errorHandler.js    # Global error handling
│   │   └── validateRequest.js # Request validation
│   ├── utils/
│   │   └── cache.js           # Redis caching utilities
│   ├── app.js                 # Express app configuration
│   ├── server.js              # Server startup with DB init
│   └── tracing.js             # OpenTelemetry SDK setup
├── docker-compose.yml         # Multi-service orchestration
├── Dockerfile                 # Node.js app container
├── tempo/
│   └── tempo.yaml            # Tempo configuration
├── grafana/
│   └── provisioning/
│       └── datasources/
│           └── datasource.yml # Grafana data source config
├── package.json              # Dependencies and scripts
└── commands.sh               # Helper commands
```

## 🔧 Key Components

### 1. OpenTelemetry Integration

#### Tracing Setup (`src/tracing.js`)
```javascript
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-grpc');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');

// Auto-instrumentation for common libraries
const instrumentations = getNodeAutoInstrumentations({
    '@opentelemetry/instrumentation-express': { enabled: true },
    '@opentelemetry/instrumentation-pg': { enabled: true },
    '@opentelemetry/instrumentation-redis': { enabled: true },
    '@opentelemetry/instrumentation-grpc': { enabled: true },    
});

// Initialize SDK
const sdk = new NodeSDK({
    traceExporter: new OTLPTraceExporter({
        url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT || 'http://tempo:4317',
    }),
    instrumentations,
    serviceName: process.env.OTEL_SERVICE_NAME || 'user-service',
});
```

#### Manual Span Creation (`src/controller/userController.js`)
```javascript
const tracer = trace.getTracer('user-service');
return tracer.startActiveSpan('createUser', async (span) => {
    try {
        // Set span attributes
        span.setAttribute(SemanticAttributes.HTTP_METHOD, 'POST');
        span.setAttribute(SemanticAttributes.HTTP_ROUTE, '/api/users');
        span.addEvent('User creation started');
        
        // Business logic
        const user = await userService.createUser(req.body);
        
        // Success attributes and events
        span.setAttribute('app.user.id', user.id);
        span.setAttribute(SemanticAttributes.HTTP_STATUS_CODE, 201);
        span.addEvent('User creation completed', {
            'app.user.id': user.id
        });
        
        res.status(201).json(user);
    } catch (error) {
        // Error handling
        span.setStatus({
            code: SpanStatusCode.ERROR,
            message: error.message,
        });
        span.recordException(error);
        next(error);
    } finally {
        span.end();
    }
});
```

### 2. Structured Logging with Trace Correlation

#### Winston Logger (`src/config/logger.js`)
```javascript
const winston = require('winston');
const opentelemetry = require('@opentelemetry/api');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json(),
    winston.format.metadata({
      fillExcept: ['message', 'level', 'timestamp', 'traceId', 'spanId']
    }),
    winston.format((info) => {
      // Automatic trace correlation
      const activeSpan = opentelemetry.trace.getActiveSpan();
      if (activeSpan) {
        const spanContext = activeSpan.spanContext();
        info.traceId = spanContext.traceId;
        info.spanId = spanContext.spanId;
      }
      return info;
    })()
  ),
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' }),
    new winston.transports.Console()
  ]
});
```

### 3. Layered Architecture

#### Request Flow
```
HTTP Request → Controller → Service → Repository → Database
     ↓            ↓          ↓         ↓          ↓
   Tracing    Business   Caching   Data      Persistence
   & Logging   Logic     Layer     Access    Layer
```

#### Data Flow Example (Create User)
```
1. POST /api/users/create
2. userController.createUser() → Creates span
3. userService.createUser() → Business logic + caching
4. userRepository.create() → Database operation
5. Response with trace correlation
```

## 🚀 Setup & Installation

### Prerequisites
- Docker Desktop
- Git

### 1. Clone Repository
```bash
git clone <repository-url>
cd user-service-opentelemetry-instrumentation
```

### 2. Start All Services
```bash
docker compose up -d --build
```

### 3. Verify Services
```bash
docker compose ps
```

Expected output:
```
NAME                     IMAGE                    STATUS
user-service-app-1       user-service             Up
user-service-postgres-1  postgres:15             Up
user-service-redis-1     redis:7                 Up
user-service-tempo-1     grafana/tempo:latest    Up
user-service-grafana-1   grafana/grafana:latest  Up
```

### 4. Check Logs
```bash
docker compose logs -f app
```

## 📡 API Endpoints

### Base URL
```
http://localhost:3000/api/users
```

### Available Endpoints

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| POST | `/create` | Create new user | `{"name": "string", "email": "string"}` |
| GET | `/` | Get all users | None |
| PUT | `/:id` | Update user by ID | `{"name": "string", "email": "string"}` |
| DELETE | `/:id` | Delete user by ID | None |

### Example Responses

#### Create User (201)
```json
{
  "id": 1,
  "name": "faizul",
  "email": "faizul@gmail.com",
  "created_at": "2024-01-15T10:30:00.000Z",
  "updated_at": "2024-01-15T10:30:00.000Z"
}
```

#### Get All Users (200)
```json
[
  {
    "id": 1,
    "name": "faizul",
    "email": "faizul@gmail.com",
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-01-15T10:30:00.000Z"
  }
]
```

## 🧪 Testing with Postman

### 1. Create User
```
Method: POST
URL: http://localhost:3000/api/users/create
Headers: Content-Type: application/json
Body:
{
  "name": "faizul",
  "email": "faizul@gmail.com"
}
```

### 2. Get All Users
```
Method: GET
URL: http://localhost:3000/api/users
```

### 3. Update User
```
Method: PUT
URL: http://localhost:3000/api/users/1
Headers: Content-Type: application/json
Body:
{
  "name": "faizul updated",
  "email": "faizul.updated@gmail.com"
}
```

### 4. Delete User
```
Method: DELETE
URL: http://localhost:3000/api/users/1
```

### 5. Test with cURL
```bash
# Create user
curl -X POST http://localhost:3000/api/users/create \
  -H "Content-Type: application/json" \
  -d '{"name": "test user", "email": "test@example.com"}'

# Get all users
curl http://localhost:3000/api/users

# Update user
curl -X PUT http://localhost:3000/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "updated user", "email": "updated@example.com"}'

# Delete user
curl -X DELETE http://localhost:3000/api/users/1
```

## 📊 Viewing Traces in Grafana

### 1. Access Grafana
```
URL: http://localhost:3001
```

### 2. Navigate to Traces
1. Click **"Explore"** in the left sidebar
2. Select **"Tempo"** as data source
3. Use TraceQL queries to search traces

### 3. TraceQL Queries

#### Search by Service
```
{service.name="user-service"}
```

#### Search by Operation
```
{service.name="user-service" && name="createUser"}
```

#### Search by HTTP Method
```
{service.name="user-service" && http.method="POST"}
```

#### Search by User ID
```
{service.name="user-service" && app.user.id="1"}
```

### 4. Trace Details
When you click on a trace, you'll see:
- **Span hierarchy** with timing
- **Attributes** (HTTP method, route, user ID, etc.)
- **Events** (User creation started, completed)
- **Status** (Success/Error)
- **Duration** of each operation

### 5. Log Correlation
- Traces are automatically correlated with logs via `traceId`
- Search logs for the same `traceId` to see detailed execution logs
- Logs are stored in `logs/combined.log` and `logs/error.log`

## 🔧 Troubleshooting

### Common Issues

#### 1. Services Not Starting
```bash
# Check service status
docker compose ps

# Check logs
docker compose logs

# Restart services
docker compose down
docker compose up -d --build
```

#### 2. Port Conflicts
```bash
# Check if ports are in use
netstat -ano | findstr :3000
netstat -ano | findstr :3001

# Stop conflicting services
```

#### 3. Database Connection Issues
```bash
# Check PostgreSQL logs
docker compose logs postgres

# Check app logs
docker compose logs app
```

#### 4. No Traces in Grafana
```bash
# Check Tempo logs
docker compose logs tempo

# Check if app is sending traces
docker compose logs app | grep "OpenTelemetry"
```

#### 5. Grafana Not Loading
```bash
# Check Grafana logs
docker compose logs grafana

# Verify Grafana is accessible
curl http://localhost:3001
```

### Debug Commands

#### Check All Service Logs
```bash
docker compose logs -f
```

#### Check Specific Service
```bash
docker compose logs -f app
docker compose logs -f postgres
docker compose logs -f tempo
docker compose logs -f grafana
```

#### Restart Specific Service
```bash
docker compose restart app
```

#### View Database Data
```bash
# Connect to PostgreSQL
docker exec -it user-service-postgres-1 psql -U user -d user_service

# List tables
\dt

# Query users table
SELECT * FROM users;
```

## 🎯 Key Features Demonstrated

### 1. Distributed Tracing
- **Automatic instrumentation** for Express, PostgreSQL, Redis
- **Manual spans** for business logic
- **Trace correlation** across service boundaries
- **Semantic attributes** for better observability

### 2. Structured Logging
- **Winston** with JSON formatting
- **Automatic trace correlation** (traceId, spanId)
- **Multiple output destinations** (files, console)
- **Error tracking** with context

### 3. Caching Strategy
- **Redis-based caching** for user data
- **Cache-aside pattern** implementation
- **Automatic cache invalidation** on updates/deletes

### 4. Error Handling
- **Global error middleware** for Express
- **Request validation** with express-validator
- **Error recording** in traces
- **Structured error responses**

### 5. Observability Stack
- **Grafana Tempo** for trace storage
- **Grafana** for visualization
- **OTLP protocol** for trace export
- **Real-time monitoring** capabilities

## 📈 Performance Benefits

### 1. Request Tracing
- **End-to-end visibility** of user requests
- **Performance bottleneck identification**
- **Latency analysis** across components

### 2. Error Debugging
- **Root cause analysis** with trace context
- **Error correlation** with business logic
- **Production debugging** capabilities

### 3. System Monitoring
- **Service health** monitoring
- **Database performance** tracking
- **Cache hit/miss** analysis

## 🎉 Conclusion

This project demonstrates a **production-ready** microservice with comprehensive observability:

- ✅ **Distributed tracing** with OpenTelemetry
- ✅ **Structured logging** with trace correlation
- ✅ **Caching** for performance optimization
- ✅ **Error handling** and validation
- ✅ **Visualization** with Grafana
- ✅ **Containerized** deployment with Docker

The implementation follows **best practices** for observability in microservices and provides a solid foundation for monitoring and debugging distributed systems.

## 📚 Additional Resources

- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Grafana Tempo Documentation](https://grafana.com/docs/tempo/)
- [Winston Logger Documentation](https://github.com/winstonjs/winston)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
