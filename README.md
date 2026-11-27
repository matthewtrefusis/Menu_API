# Menu API

A REST API built with Node.js, Express, and MongoDB for serving menu data.

## Prerequisites

- Node.js and npm
- MongoDB Community Server running locally, or a MongoDB Atlas cluster

## Setup

1. Clone the repository and install its dependencies:

   ```bash
   git clone https://github.com/matthewtrefusis/Menu_API.git
   cd Menu_API
   npm install
   ```

2. Set up MongoDB:

   - **Local MongoDB:** Install MongoDB Community Server and make sure the MongoDB service is running. The API connects by default to `mongodb://127.0.0.1:27017/menu`; MongoDB creates the `menu` database when data is first written.
   - **MongoDB Atlas:** Create a cluster, add a database user, and allow your development machine's IP address in Network Access. Copy the cluster connection string and include the database name `menu`.

3. Configure the database connection. Copy `.env.template` to `.env` in the project root and replace the placeholders in `DATABASE_URL` with your Atlas credentials and cluster address, using `menu` for `<database>`:

   ```env
   DATABASE_URL=mongodb+srv://<username>:<password>@<cluster>/<database>?retryWrites=true&w=majority
   ```

   Keep `.env` private; it is excluded from Git. For local MongoDB, you can instead set `DATABASE_URL=mongodb://127.0.0.1:27017/menu`, or omit `.env` to use that default.

4. Start the API:

   ```bash
   npm run dev
   ```

   The server listens on `http://localhost:8080`. It serves menu endpoints under `/menu` and allows browser requests from `http://localhost:4200`. The development process stays running; use `Ctrl+C` to stop it.

5. Verify the API from a second PowerShell window:

   ```powershell
   Invoke-WebRequest -UseBasicParsing http://localhost:8080/menu
   ```

   A `200` response with JSON confirms the API can reach MongoDB. An empty array means no menu items are stored yet; a `503` response means the database is not connected.

### Atlas DNS

The application configures Node.js to use Cloudflare DNS (`1.1.1.1` and `1.0.0.1`) to resolve MongoDB Atlas SRV records. Your network must allow DNS queries to those servers. If your network requires a different resolver, use an approved DNS server in the application configuration.

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/menu` | Get all menu items |
| `GET` | `/menu/:id` | Get a menu item |
| `POST` | `/menu` | Create a menu item |
| `PATCH` | `/menu/:id` | Update a menu item |
| `DELETE` | `/menu/:id` | Delete a menu item |

Requests that create or update items should use a JSON body. A menu item requires `name` and `price`; `description`, `category`, and `imageUrl` are optional.
