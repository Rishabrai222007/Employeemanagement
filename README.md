# Employee Management System

A MERN stack project for HR, payroll, and leave management.

## Features

- Employee directory with add, edit, and delete actions
- HR dashboard with employee, payroll, leave, and department metrics
- Leave request review with approve and reject actions
- Payroll register with paid and hold statuses
- MongoDB support through Mongoose models
- In-memory fallback data when MongoDB is not connected

## Run Locally

```bash
npm install
npm run dev
```

The frontend runs at:

```text
http://localhost:5173
```

The backend runs at:

```text
http://localhost:5000
```

## MongoDB Setup

Copy the example environment file:

```bash
copy server\.env.example server\.env
```

Then update `server\.env` if needed:

```text
MONGODB_URI=mongodb://127.0.0.1:27017/employee_management_system
```

Seed MongoDB with sample HR data:

```bash
npm run seed
```

If MongoDB is not running, the API still serves sample in-memory data so the UI can be opened and tested.

## Learning The Backend

Start with `server/BACKEND_GUIDE.md`. It explains the backend in a simple order:

1. `server/src/server.js`
2. `server/src/routes`
3. `server/src/data/hrData.js`
4. `server/src/data/sampleData.js`
5. `server/src/models`
