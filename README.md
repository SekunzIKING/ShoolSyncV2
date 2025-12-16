# King David Academy — Local setup

This repo contains a small Express/Mongo backend and a static frontend. Quick steps to run locally:

1. Install Node.js (v18+ recommended) and MongoDB (or use Atlas).

2. Backend

```bash
cd backend
npm install
# create a .env file if you want to override defaults, e.g.
# MONGO_URI=mongodb://localhost:27017/kda_demo
# JWT_SECRET=some_long_secret
# ADMIN_EMAIL=admin@example.com
# ADMIN_PASSWORD=secret123
npm run start
```

The server will run on port 4000 by default. It also serves the frontend files so you can open http://localhost:4000 in a browser.

3. Frontend

The frontend is static and is served by the backend when available. If you prefer to open files directly, the frontend will attempt to contact `http://localhost:4000/api` for API calls.

4. Notes & troubleshooting

- Ensure MongoDB is running or point `MONGO_URI` to a running database.
- Use the `ADMIN_EMAIL` and `ADMIN_PASSWORD` env vars to create an initial admin user automatically on first run.
- If you see CORS errors when hosting frontend separately, run the backend and access the frontend via `http://localhost:4000`.

If you want, I can also add a small GitHub Actions workflow to run a basic lint/test step before pushing.
