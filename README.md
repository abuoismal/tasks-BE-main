# Task Management API — Node.js/Express Backend

REST API backend for the Angular task management frontend ([front](https://github.com/abuoismal/front)).

## Features
- RESTful endpoints organized with controllers, models, and routes
- User and admin models with JWT-based auth
- Swagger API documentation (swagger.json)
- MongoDB persistence via Mongoose

## Tech Stack
- Node.js, Express.js, JavaScript
- MongoDB, Mongoose
- Swagger (OpenAPI)

## Getting Started
```bash
npm install
```
Create a `.env` file with your own MongoDB connection string and JWT secret (never commit real credentials), then run:
```bash
node app.js
```
API documentation is available through the bundled Swagger definition (`swagger.json`).
