# Placeholder Site

A compact, noir-themed holding page with a small interactive message button, served by Express.

## Run

```sh
npm install
npm start
```

Open `http://localhost:3000`. The server reads `PORT` from the environment and defaults to 3000.

Alternatively:

```sh
docker compose up --build
```

## Customize

Edit `index.html` for copy and button messages, and `index.css` for the appearance. `server.js` serves the page and static files.

## Scope

This is a small visual experiment with no database or application API. Express currently serves the entire repository directory as static content. Restrict that root to public assets before adding private configuration files or deploying it with secrets nearby.
