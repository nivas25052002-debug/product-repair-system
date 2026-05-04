# Product Repair System

A full-stack MERN application for managing product repair requests. It features role-based access control for Customers, Technicians, and Administrators.

## Project Structure

- `backend/`: Node.js, Express, MongoDB (Mongoose) API server.
- `frontend/`: React.js (Vite), Tailwind CSS frontend SPA.

## Prerequisites

- Node.js installed
- MongoDB installed locally or a MongoDB Atlas URI

## Setup Instructions

### 1. Database Setup
1. Ensure MongoDB is running locally on port `27017` or have an Atlas connection string ready.
2. In the `backend/.env` file, update the `MONGO_URI` if necessary (defaults to `mongodb://127.0.0.1:27017/product_repair_system`).

### 2. Backend Setup
1. Open a terminal and navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Start the development server:
   ```bash
   node server.js
   ```
   *The server will start on port 5000.*

### 3. Frontend Setup
1. Open a new terminal and navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Start the Vite development server:
   ```bash
   npm run dev
   ```
   *The app will be accessible at http://localhost:5173*

## Usage

1. Open the frontend URL in your browser.
2. **Register a User**: Create a new account. You can select the "Administrator" role for your first account to test all features.
3. **Register a Technician**: Create another account and select the "Technician" role.
4. **Register a Customer**: Create an account with the "Customer" role.
5. Log in as the Customer and submit a repair request (uploading an image is optional).
6. Log in as the Administrator to assign the request to the Technician.
7. Log in as the Technician to view assigned tasks, update the status to "In Progress", and add notes.

## API Endpoints (Quick Reference)

### Auth
- `POST /api/auth/register` - Create an account
- `POST /api/auth/login` - Login

### Repairs
- `POST /api/repairs` - Submit a request
- `GET /api/repairs` - Get requests (Contextual based on role)
- `PUT /api/repairs/:id/status` - Update status/notes (Tech/Admin)
- `PUT /api/repairs/:id/assign` - Assign to tech (Admin)

### Users
- `GET /api/users` - List all users (Admin)
- `PUT /api/users/:id/role` - Update a user's role (Admin)
