<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

# NestJS REST API Tutorial

This project is a hands-on implementation of a full REST API using NestJS, based on Dave Gray's 3-hour YouTube tutorial series. It builds a scalable API with CRUD operations for users/employees, including database integration and advanced features.

## Features
- **Core NestJS Concepts:** Modules, Controllers, Services, Dependency Injection.
- **Routing & CRUD:** GET, POST, PATCH, DELETE endpoints with params, query, and body handling.
- **Validation & DTOs:** Using ValidationPipe, Class-Validator for data schemas.
- **Database:** Prisma ORM with Neon (serverless Postgres) for migrations and queries.
- **Advanced:** CORS, Rate Limiting (Throttler), Custom Logging, Global Exception Filters (catches Prisma errors too).
- **Testing:** Endpoints tested with Thunder Client/Postman.

## Prerequisites
- Node.js (LTS version)
- NestJS CLI: `npm i -g @nestjs/cli`
- TypeScript knowledge
- Optional: Node.js & Express basics (recommended from Dave Gray's course)

## Installation
1. Clone the repo: `git clone https://github.com/your-username/nestjs-rest-api-tutorial.git`
2. Install dependencies: `npm install`
3. Set up .env for database (Neon/Prisma URL).
4. Run migrations: `npx prisma migrate dev --name init`
5. Start dev server: `npm run start:dev`

## Usage
- API base: `http://localhost:3000/api/employees`
- Endpoints:
  - GET `/api/employees` - Get all employees (optional ?role=ADMIN)
  - GET `/api/employees/:id` - Get one
  - POST `/api/employees` - Create (body: {name, email, role})
  - PATCH `/api/employees/:id` - Update
  - DELETE `/api/employees/:id` - Delete

## Learnings
Followed the tutorial step-by-step: From CLI setup to production-ready features like error handling and logging.

## Credits
- Tutorial by Dave Gray (YouTube link: [insert video link here])
- Tools: NestJS, Prisma, NeonDB

Feel free to fork and improve!
