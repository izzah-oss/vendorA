# Vendor A API Service

### Legacy Product Data Provider — Banyuwangi Integrator

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Node.js](https://img.shields.io/badge/Node.js-Runtime-339933?logo=nodedotjs)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-Framework-black?logo=express)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)](https://www.postgresql.org/)
[![Neon](https://img.shields.io/badge/Neon-Cloud%20Database-00E599?logo=neon)](https://neon.tech/)

**Vendor A API Service** is a backend service developed as part of the Banyuwangi Integrator project. It provides access to legacy-format product data through a RESTful API connected to PostgreSQL hosted on Neon.

The service acts as a product data provider, exposing vendor-specific product attributes that can be consumed by a centralized integration system for further mapping and normalization.

---

## Project Overview

Vendor A represents a legacy vendor system with its own product data structure and field naming conventions.

The service provides a REST API that retrieves product records from the `products_vendor_a` table and returns them in JSON format.

The API preserves the original Vendor A data structure, allowing the integration service to handle the transformation process independently.

## Key Features

- RESTful API development using Express.js.
- PostgreSQL database connectivity through Neon.
- Retrieval of legacy-format product information.
- JSON-based API responses.
- API health-check endpoint.
- CORS middleware support.
- Centralized error handling.
- Environment-based configuration.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| JavaScript | Programming language |
| Node.js | Backend runtime |
| Express.js | REST API framework |
| PostgreSQL | Relational database |
| Neon | Cloud database hosting |
| node-postgres (`pg`) | Database connectivity |
| dotenv | Environment configuration |
| CORS | Cross-origin resource sharing |
| Nodemon | Development utility |

---

## API Documentation

The service exposes two HTTP GET endpoints.

### 1. Health Check

Checks whether the Vendor A API service is running.

**Endpoint:**

```http
GET /status
```

**Example Response:**

```json
{
  "ok": true,
  "service": "vendor-a-api"
}
```

### 2. Get Legacy Products

Retrieves product records from the Vendor A database.

**Endpoint:**

```http
GET /products/legacy
```

**Database Query:**

```sql
SELECT kd_produk, nm_brg, hrg, ket_stok
FROM products_vendor_a
ORDER BY kd_produk ASC;
```

**Example JSON Response:**

```json
[
  {
    "kd_produk": "A001",
    "nm_brg": "Sample Product",
    "hrg": "150000",
    "ket_stok": "Tersedia"
  }
]
```

### Response Field Description

| Field | Data Type | Description |
|---|---|---|
| `kd_produk` | String | Product identifier |
| `nm_brg` | String | Product name |
| `hrg` | String | Original product price |
| `ket_stok` | String | Product stock description |

The API returns the original vendor-specific structure without performing normalization.

---

## Database Structure

The service retrieves data from the following PostgreSQL table:

**Table: `products_vendor_a`**

| Column | Description |
|---|---|
| `kd_produk` | Product code |
| `nm_brg` | Product name |
| `hrg` | Product price |
| `ket_stok` | Stock description |

The database connection is managed through a separate `db.js` module.

---

## Project Structure

```text
vendorA/
│
├── index.js
│   └── Express API server
│
├── db.js
│   └── Neon PostgreSQL connection
│
├── package.json
│   └── Dependencies and scripts
│
├── package-lock.json
│   └── Dependency lockfile
│
└── .gitignore
    └── Excluded files
```

---

## Getting Started

### Prerequisites

- Node.js
- npm
- PostgreSQL / Neon account
- Git

### 1. Clone Repository

```bash
git clone https://github.com/izzah-oss/vendorA.git
```

### 2. Navigate to Project Directory

```bash
cd vendorA
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Configure the database connection variables required by `db.js`.

For example, if the connection module uses `DATABASE_URL`:

```env
DATABASE_URL=your_neon_database_connection_string
```

Keep database credentials private and never commit environment files to GitHub.

### 5. Run the Application

```bash
npm start
```

### 6. Development Mode

```bash
npm run dev
```

The default local server address is:

```text
http://localhost:3001
```

---

## Integration with Banyuwangi Integrator

Vendor A serves as one of the independent data sources in the Banyuwangi Integrator ecosystem.

Its legacy-format product data can be consumed by the central integration service and transformed into a standardized product structure.

**Integration Endpoint:**

```text
GET /products/legacy
```

**Related Projects:**

- [Banyuwangi Integrator](https://github.com/izzah-oss/banyuwangi-integrator)
- [Vendor B API](https://github.com/izzah-oss/vendor-b)

---

## Engineering Highlights

This project demonstrates practical implementation of:

- REST API development using Express.js.
- Database integration with PostgreSQL.
- Cloud database connectivity using Neon.
- Legacy data exposure through JSON APIs.
- Middleware implementation using CORS.
- API health monitoring.
- Backend error handling.
- Modular database connection management.

---

## Project Information

| Attribute | Details |
|---|---|
| Project Name | Vendor A API Service |
| Project Category | Backend Development |
| Programming Language | JavaScript |
| Runtime | Node.js |
| Framework | Express.js |
| Database | PostgreSQL (Neon) |
| API Architecture | REST API |
| Default Port | 3001 |
| Parent Project | Banyuwangi Integrator |

---

## Author

**izzah-oss**

Backend Development & System Interoperability Project

- GitHub: [@izzah-oss](https://github.com/izzah-oss)
- Repository: [Vendor A API](https://github.com/izzah-oss/vendorA)
- Main Project: [Banyuwangi Integrator](https://github.com/izzah-oss/banyuwangi-integrator)

---

*Part of the Banyuwangi Integrator ecosystem — demonstrating REST API development, legacy data integration, and PostgreSQL connectivity.*
