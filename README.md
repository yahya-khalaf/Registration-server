# Registration Server

A small Node.js and Express API that registers patients for a telemedicine platform. It validates the sign-up form, checks that the email is new, hashes the password with bcrypt and stores the user in PostgreSQL.

It is the backend for [Registration-Frontend](https://github.com/yahya-khalaf/Registration-Frontend).

![Node.js](https://img.shields.io/badge/Node.js-Express-339933) ![PostgreSQL](https://img.shields.io/badge/DB-PostgreSQL-336791) ![License](https://img.shields.io/badge/license-GPL--3.0-blue)

## API

| Method | Route | Body | Result |
| :--- | :--- | :--- | :--- |
| `POST` | `/register` | `fName`, `lName`, `email`, `password`, `gender`, `phone` | Creates the user and returns it (without the password) |
| `GET` | `/` | | Health check |

Password rule: at least 8 characters, with one letter, one number and one special character.

## Run locally

Requirements: Node.js 18 or newer and a PostgreSQL database.

```bash
git clone https://github.com/yahya-khalaf/Registration-server.git
cd Registration-server
npm install
psql -d <your-db> -f Database.sql   # creates the users table
npm run dev                          # http://localhost:4000
```

Create a `.env` file with:

| Name | Purpose |
| :--- | :--- |
| `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` | PostgreSQL connection (SSL is on) |
| `PORT` | Port to listen on (default `4000`) |

Quick test:

```bash
curl -X POST http://localhost:4000/register \
  -H "Content-Type: application/json" \
  -d '{"fName":"Sara","lName":"Ali","email":"sara@example.com","password":"Passw0rd!","gender":"Female","phone":"01000000000"}'
```

## Project structure

```text
app.js                 Express app
Routes/Register.js     Route definitions
Controllers/Register.js  Validation and sign-up logic
Database/Register.js   PostgreSQL queries
Database.sql           Table schema
Utilities.js           Password rule
middleware/User/       JWT helpers (not wired to a route yet)
```

## License

GPL-3.0. See [LICENSE](LICENSE).

## Developer

Developed by **Yahya Alariny**. Questions or collaboration: [yahya.alariny.org](https://yahya.alariny.org/).
