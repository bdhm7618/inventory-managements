# Inventory Management API

A RESTful API for managing inventory, products, and stock levels, built with **Go**.

This service provides a clean, high-performance HTTP API for tracking products,
categories, and stock movements — designed with simplicity, explicitness, and
maintainability in mind, following idiomatic Go practices.

---

## 🚀 Tech Stack

- **Language:** Go 1.25+
- **HTTP:** Go standard library (`net/http`) — no heavy framework, fast and dependency-light
- **Architecture:** Layered structure (handlers → services → storage)

---

## 📁 Project Structure

```
inventory-managements/
├── go.mod                 # Module definition & dependencies
├── cmd/
│   └── api/
│       └── main.go        # Application entry point (HTTP server)
└── internal/              # Private application code (grows as the project evolves)
    ├── models/            # Domain models (Product, Category, ...)
    ├── handlers/          # HTTP handlers (request/response logic)
    └── storage/           # Data persistence layer
```

> The structure grows incrementally — folders are added when there is a real need
> for them, following Go's "start simple" philosophy.

---

## 🛠️ Getting Started

### Prerequisites

- [Go 1.25+](https://go.dev/dl/) installed

### Run the server

```bash
# Clone the repository
git clone https://github.com/bdhm7618/inventory-managements.git
cd inventory-managements

# Run the API
go run ./cmd/api
```

The server starts on **http://localhost:8080**.

### Build a binary

```bash
go build -o bin/inventory ./cmd/api
```

---

## 📡 API Endpoints

| Method | Endpoint     | Description              | Status         |
|--------|--------------|--------------------------|----------------|
| `GET`  | `/`          | Health check             | ✅ Available   |
| `GET`  | `/products`  | List all products        | 🚧 In progress |
| `POST` | `/products`  | Create a new product     | 🚧 Planned     |
| `GET`  | `/products/{id}` | Get a single product | 🚧 Planned     |
| `PUT`  | `/products/{id}` | Update a product     | 🚧 Planned     |
| `DELETE` | `/products/{id}` | Delete a product   | 🚧 Planned     |

---

## 🗺️ Roadmap

- [x] Basic HTTP server setup
- [ ] Product CRUD endpoints (JSON)
- [ ] Category management
- [ ] Persistent storage (database)
- [ ] Input validation & structured error handling
- [ ] Middleware (logging, authentication)
- [ ] Stock movement tracking & reporting

---

## 📄 License

This project is currently unlicensed. All rights reserved.
