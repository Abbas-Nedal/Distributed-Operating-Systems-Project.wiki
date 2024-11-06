# Bazar.com - World's Smallest Book Store

**Bazar.com** is a simple bookstore web application designed with a two-tier microservices architecture. The application supports the sale of four books with minimal features and RESTful communication between components.

## Overview

Bazar.com uses a microservices architecture and consists of the following main components:

1. **Frontend Service**: Manages user requests (Postman is used for testing).
2. **Catalog Service**: Manages the book inventory, including book information and stock.
3. **Order Service**: Processes purchase requests and maintains order details.

## Features

- **Search**: Search for books by topic and view available options.
- **Info**: Get detailed information about a specific book, such as stock and price.
- **Purchase**: Purchase a book and update stock accordingly.
- **API Documentation**: Interactive API documentation using Swagger UI.

## Technologies Used

- **Node.js** with **Express.js** for backend services
- **Sequelize ORM** for database management
- **SQLite** as a lightweight database
- **Docker** for containerization and environment management
- **Swagger UI** for API documentation
- RESTful API design for communication

## Architecture

### Microservices Architecture

Bazar.com is designed using a microservices architecture with three main services:

- **Frontend Service**: Receives and processes user requests, forwarding them to backend services.
- **Catalog Service**: Handles book inventory, supports search and information retrieval, and updates for books.
- **Order Service**: Manages purchases, verifies stock, and updates the catalog service when books are sold.

### Components

1. **Redis Caching**: Optimizes performance by storing frequently accessed data.
2. **Nginx Load Balancer**: Distributes requests evenly across services to manage traffic and improve uptime.

## REST API Documentation

### Catalog Service

1. **GET** `/catalog/search/:topic` - Returns a list of books for a specific topic.
    ```json
    [
      {
        "id": 1,
        "title": "How to get a good grade in DOS in 40 minutes a day"
      },
      {
        "id": 2,
        "title": "RPCs for Noobs"
      }
    ]
    ```

2. **GET** `/catalog/info/:itemNumber` - Returns detailed information for a specific book.
    ```json
    {
      "title": "RPCs for Noobs",
      "quantity": 5,
      "price": 50
    }
    ```

3. **PUT** `/catalog/update/:itemNumber` - Updates the cost or quantity of a book in stock.

### Order Service

1. **POST** `/order/purchase/:id` - Purchases a book and decreases its stock.
    ```json
    {
      "message": "Book purchased successfully",
      "order": {
        "bookId": 1,
        "quantity": 1
      }
    }
    ```

2. **PUT** `/order/update-stock/:id` - Updates the stock of a specific book.
    ```json
    {
      "message": "Book stock updated successfully"
    }
    ```

## Database Schema

### Catalog Table

| Column   | Type    | Description                          |
|----------|---------|--------------------------------------|
| id       | INTEGER | Primary key for each book           |
| title    | TEXT    | Book title                          |
| quantity | INTEGER | Number of books in stock            |
| price    | REAL    | Price of each book                  |
| topic    | TEXT    | Book topic (e.g., 'distributed systems') |

### Orders Table

| Column      | Type    | Description                       |
|-------------|---------|-----------------------------------|
| id          | INTEGER | Primary key for each order       |
| bookId      | INTEGER | ID of the purchased book         |
| quantity    | INTEGER | Quantity of the book ordered     |

## Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/bazar-com.git
   cd bazar-com
