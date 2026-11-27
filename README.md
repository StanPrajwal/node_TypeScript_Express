# Express + TypeScript REST API

A REST API built with Express and TypeScript. It's organised in layers (routes → controllers → services → DAO) and includes MongoDB (Mongoose), JWT authentication and bcrypt password hashing.

## Features

- **Products CRUD** at `/products`. Data is stored in a JSON file.
- **Auth module:** login with a bcrypt password check that returns a signed JWT
- **User module:** register, update and delete user accounts in MongoDB, with a Mongoose schema and role enum
- **Shared response helper** that returns a consistent `{ status, message, data }` shape using `http-status` codes
- Configured with environment variables through `dotenv`

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/products/addproduct` | Create a product |
| GET | `/products/getall` | List products |
| PUT | `/products/update/:id` | Update a product |
| DELETE | `/products/remove/:id` | Delete a product |
| POST | `/api/auth/login` | Log in and get a JWT\* |
| POST | `/api/user/newuser` | Register a user\* |
| PATCH | `/api/user/update/:id` | Update a user\* |
| DELETE | `/api/user/remove/:id` | Delete a user\* |

\* The auth and user routers are written but commented out in `src/app.ts`. Uncomment them to enable these routes.

## Tech stack

Node.js · Express 4 · TypeScript · Mongoose 7 · jsonwebtoken · bcrypt · nodemon + ts-node

## Project structure

```
src/
├── app.ts                      # server bootstrap
├── router/                     # auth + user routes
├── controller/                 # products router
├── modules/{auth,user}/        # controllers + services
├── database/
│   ├── connection.mongo.ts
│   ├── dao/                    # data access
│   └── schema/                 # Mongoose schemas
├── util/                       # bcrypt + JWT helpers
└── shared/                     # response helpers
```

## Run locally

Create `.env.development` in the project root:

```
PORT=5000
MONGO_URL=mongodb://localhost:27017/app
JWT_KEY=change-me
```

```bash
npm install
npx ts-node src/app.ts      # http://localhost:5000
```
