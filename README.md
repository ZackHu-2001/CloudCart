# CloudCart E-commerce Platform

A modern microservices-based e-commerce platform built with Spring Boot and Spring Cloud.

## Architecture

- **API Gateway**: Spring Cloud Gateway
- **Service Discovery**: Eureka Server
- **User Service**: User management and authentication
- **Product Service**: Product catalog and search
- **Order Service**: Order processing
- **Payment Service**: Payment processing
- **Notification Service**: Email and SMS notifications

## Quick Start

```bash
# Start development environment
./scripts/start-dev.sh

# Access services
- Gateway: http://localhost:8080
- Eureka: http://localhost:8761

# Services

| Service | Port | Description |
|---------|------|-------------|
| Gateway | 8080 | API Gateway |
| Discovery | 8761 | Eureka Server |
| User Service | 8081 | User Management |
| Product Service | 8082 | Product Catalog |
| Order Service | 8083 | Order Processing |
| Payment Service | 8084 | Payment Processing |
