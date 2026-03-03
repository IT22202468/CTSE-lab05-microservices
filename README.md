# Microservices Lab

## Architecture
- Item Service (Port 8081)
- Order Service (Port 8082)
- Payment Service (Port 8083)
- API Gateway (Port 8080)

## Technologies Used
- Spring Boot
- Spring Cloud Gateway
- Docker
- Docker Compose

## How to Run

1. Build jars:
   ./mvnw clean package -DskipTests

2. Run using Docker:
   docker compose up --build

## Testing

All requests go through:
http://localhost:8080

Endpoints:
GET /items
GET /orders
GET /payments
POST /items
POST /orders
POST /payments/process