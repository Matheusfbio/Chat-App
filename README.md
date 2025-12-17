# Chat app 💬 using websockets (Nodejs, Express & Socket.io)

We are going to develop a chat application using Express, Websockets. Tough you can use plain websockets but we would be using a library called Socket.io - which is wrapper around Websockets, its super easy to use and provies a fallback to xhr requests until the websocket connection is established.

The frontend-ui is based on Flexbox, no external UI libraries are used, so you can modify it as per your liking.

---

## What is Websocket ?

WebSockets are an alternative to HTTP communication in Web Application, they offer full-duplex communication, that is, it is, bi-directional and that means the data can flow in both ways, so it can flow from client to the server and also from server to the client.

---

## To start setting up the project

Step 1: Clone the repo

```bash
git clone https://github.com/trulymittal/chat-socket.io.git
```

Step 2: cd into the cloned repo and run:

```bash
npm install
```

Step 3: Start the chat app (development mode)

```bash
npm run dev
```

Step 4: Start the chat app

```bash
npm start
```

## Author

- [**Truly Mittal**](https://trulymittal.com)

## Contribute

You can fork this repo and send me a PR.

## License

This project is licensed under the MIT License.

## Deploying the frontend to Netlify

- The frontend (static files) are inside the `public/` folder and are ready to be hosted on Netlify.
- This repository includes a `netlify.toml` which configures Netlify to publish the `public/` directory.
- Netlify hosts static sites only; it does not support long-lived WebSocket servers. The chat backend (Socket.io server in `app.js`) must be hosted on a platform that supports WebSockets (Heroku, Railway, Fly, Render, DigitalOcean App Platform, or a VPS).

Steps to deploy frontend to Netlify:

1. Push this repo to GitHub.
2. In Netlify, create a new site and connect your GitHub repo.
3. Netlify will detect the `netlify.toml` and run `npm run build` (which is a no-op here) and publish the `public/` folder.
4. After the site is published, open `public/index.html` and update the `<meta name="socket-server">` content to point to your deployed backend URL (e.g. `https://my-chat-backend.example`).

Steps to host the Socket.io backend:

- Deploy `app.js` to any service that supports persistent Node.js servers and WebSockets. Ensure environment variable `PORT` is set by the host. Example platforms: Heroku, Railway, Render, Fly.io.
- Make sure the backend is reachable over HTTPS (recommended) and that CORS/socket origins are allowed if needed.

If you want, I can also help you create a small deployment guide for a specific host (Railway/Render/Heroku). Let me know which provider you prefer.
