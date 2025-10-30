# Simple Users API

This small Node.js project demonstrates a simple REST API using Express and Mongoose.

Folder structure

config/
  - .env        # environment variables (MONGO_URI, PORT)
models/
  - User.js     # Mongoose model
server.js       # Express server with CRUD routes

Getting started

1. Install dependencies (already run in this workspace):

   npm install

2. Configure your database in `config/.env`. By default it uses a local MongoDB:

   MONGO_URI=mongodb://127.0.0.1:27017/usersdb
   PORT=3000

3. Start the server:

   node server.js

Routes

GET /users
  - Returns all users.

POST /users
  - Create a new user. Send JSON body, e.g. { "name": "Alice", "email": "a@example.com", "age": 30 }

PUT /users/:id
  - Update an existing user by id. Body may include any user fields.

DELETE /users/:id
  - Delete a user by id.

Testing with curl (PowerShell)

Create user:

```powershell
curl -Method POST -Uri http://localhost:3000/users -Body (ConvertTo-Json @{ name = 'Alice'; email = 'alice@example.com'; age = 28 }) -ContentType 'application/json'
```

Get users:

```powershell
curl http://localhost:3000/users
```

Update user:

```powershell
curl -Method PUT -Uri http://localhost:3000/users/<id> -Body (ConvertTo-Json @{ age = 29 }) -ContentType 'application/json'
```

Delete user:

```powershell
curl -Method DELETE http://localhost:3000/users/<id>
```

You can also use Postman to exercise the endpoints.
