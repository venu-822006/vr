VR Vegetables

VR Vegetables is a modern, responsive, and complete e-commerce platform designed for a local vegetable delivery business. Customers can browse fresh vegetables, add products to their cart, place orders, and manage their purchases through an easy-to-use online interface.

Technology and Architecture

The application is divided into two main parts: a Frontend and a Backend.

Frontend

The frontend is built using Next.js and React and is designed to provide a fast, responsive, and user-friendly shopping experience. It can be deployed using Vercel.

Backend

The backend is developed using Node.js and Express.js. It handles APIs, authentication, orders, products, and other business logic. BullMQ is used for background jobs and queue processing.

Database

PostgreSQL is used as the main database and can be hosted on Supabase.

Cache and Queues

Upstash Redis is used for caching and queue management. This allows background tasks and frequently accessed data to be handled efficiently.

Deployment

The application is designed around a zero-cost hosting setup, using:

* Vercel – Frontend hosting
* Render – Backend API and background worker
* Supabase – PostgreSQL database
* Upstash – Redis and queue services

This setup makes the project suitable for deploying a small local vegetable delivery business without requiring a paid server initially.

Running the Project Locally

For local development, Docker can be used to run PostgreSQL, Redis, and MinIO, which acts as an S3-compatible object storage service.

Prerequisites

The following software is required:

* Docker and Docker Compose
* Node.js 20 or later

Environment Setup

First, the example environment files should be copied and configured with the required values:

```bash
cp .env.example .env
cp backend/.env.example backend/.env
```

Start Local Services

The required database, Redis server, and MinIO storage can then be started using:

```bash
docker-compose up -d db redis minio minio-init
```

A few seconds should be allowed for MinIO to finish creating and initializing its storage bucket.

Start the Backend

The backend can be started with:

```bash
cd backend
npm install
npm run start
```

The backend API will normally be available at:

http://localhost:5000

Start the Frontend

From the project root, the frontend can be started with:

```bash
npm install
npm run dev
```

The frontend will normally be available at:

http://localhost:5173

Deployment

The application can be deployed to the internet using the free-tier services mentioned above.

1. Create a GitHub Repository

The project should first be pushed to a GitHub repository so that the hosting platforms can access the source code.

2. Set Up the Database

A PostgreSQL database should be created using Supabase. The database connection details should then be added to the application's environment variables.

3. Set Up Redis

A Redis database should be created using Upstash. The Redis connection details should also be added to the backend environment variables.

4. Deploy the Backend

The backend can be deployed through Render.

The repository can be connected to Render, and the `render.yaml` configuration can be used to create the required backend services. The required environment variables should be provided during deployment.

5. Deploy the Frontend

The frontend can be deployed through Vercel by connecting the same GitHub repository.

The frontend's `API_URL` environment variable should be configured with the URL of the deployed Render backend.

Once the frontend and backend are connected, customers can access the VR Vegetables website online and interact with the backend API.

Overall Flow

The basic application flow is:

Customer → Next.js Frontend → Express.js API → PostgreSQL Database

For background processing:

Backend → BullMQ → Upstash Redis → Background Worker

For local file or object storage:

Application → MinIO

This architecture provides a clean separation between the user interface, business logic, database, background processing, and storage, while keeping the project suitable for a small-scale vegetable delivery business.
