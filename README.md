# DialiEase Backend

This is the backend server for the DialiEase application, built with Node.js, Express, and MySQL.

## Prerequisites

- **Node.js**: Ensure you have Node.js installed.
- **MySQL**: The server connects to a MySQL database.

## Installation

1.  Navigate to the backend directory:
    ```bash
    cd my-backend
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```

## Configuration

Create a `.env` file in the root of the `my-backend` directory with the following variables:

```env
PORT=3000
DB_HOST=your_db_host
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=your_db_name
```

*Note: The current implementation also has hardcoded credentials in `index.js` for a cloud database.*

## Running the Server

To start the server, run:

```bash
node index.js
```

The server will be available at `http://localhost:3000`.

## API Endpoints

- `GET /`: Check if server is running.
- `POST /api/login`: User login.
- `GET /api/user/:id`: Retrieve user profile.
- `GET /api/treatments/today/:userID`: Get today's treatment stats.
- `POST /api/queue`: Get a queue number.
- *(See `index.js` for a full list of endpoints)*
