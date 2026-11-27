# Expense Tracker: run it with Docker

Runs the expense tracker on your computer using ready-made images. You don't need the source code.

## Before you start

- Install and open **Docker Desktop**. Wait until it says it is running.
- This needs an Apple Silicon Mac or another arm64 computer.

## Setup

1. Download this folder and open a terminal inside it.

2. Create your settings file:

   ```sh
   cp .env.example .env
   ```

3. Fill in the three values in `.env`. Use the values you were sent, or generate new ones with this command, which prints a random string:

   ```sh
   openssl rand -hex 32
   ```

   Run it once for each value. `POSTGRES_PASSWORD`, `JWT_SECRET`, and `FRONTEND_SESSION_SECRET` must each have a value.

4. Start the app:

   ```sh
   docker compose up -d
   ```

   The first run downloads the images, which takes a few minutes.

5. Check that the three services are running:

   ```sh
   docker compose ps
   ```

## Use it

- App: http://localhost:3001 (choose **Create an account** the first time)
- API documentation: http://localhost:3000/docs

Your database starts empty. You'll see only the data you create.

## Common commands

Run these in this folder:

```sh
docker compose ps              # Show service status
docker compose logs -f api     # Follow the API log (Ctrl+C to stop)
docker compose stop            # Stop, keep data
docker compose start           # Start again after stopping
docker compose down            # Remove containers, keep data
```

`docker compose down` keeps your data in the `postgres-data` volume. Don't add `-v` unless you want to delete all data.

## Troubleshooting

- **"unauthorized" when downloading images:** The images may be private. Ask the person who shared this folder to give you access, then run `docker login`.
- **Port already in use:** Set `API_PORT` or `WEB_PORT` in `.env` to another number, then run `docker compose up -d` again.
- **Something failed to start:** Run `docker compose logs api` and `docker compose logs web` to see the error.
- **Secret not set:** Compose stops with a message naming the missing value in `.env`.
