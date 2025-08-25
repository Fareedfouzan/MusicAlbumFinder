# Codedex Spotify API Project — Album Finder

Small React + Vite app that searches Spotify for an artist and displays their albums using the Client Credentials flow.

## Quick start

1. Install dependencies:
```sh
npm install
```

2. Create a .env with your Spotify app credentials (this repo excludes .env via [.gitignore](.gitignore)):
```env
VITE_CLIENT_ID=your_spotify_client_id
VITE_CLIENT_SECRET=your_spotify_client_secret
```

3. Run the dev server:
```sh
npm run dev
```

Open http://localhost:5173

## How it works

- The app fetches an access token from Spotify in [`src/App.jsx`](src/App.jsx) using the Client Credentials flow (see [`clientId`](src/App.jsx) and [`clientSecret`](src/App.jsx)).
- The search logic is in [`search()`](src/App.jsx) which:
  - Finds the artist ID from the search query.
  - Fetches the artist's albums and stores them in the [`albums`](src/App.jsx) state.
- Token retrieval runs once inside the component's [`useEffect`](src/App.jsx).

## Important files

- Project entry: [index.html](index.html) and [src/main.jsx](src/main.jsx)  
- App UI and logic: [src/App.jsx](src/App.jsx)  
- Styling: [src/App.css](src/App.css), [src/index.css](src/index.css)  
- Vite config: [vite.config.js](vite.config.js)  
- Package manifest: [package.json](package.json)  
- ESLint config: [.eslintrc.cjs](.eslintrc.cjs)  
- Env: [.env](.env) (not included in repo)  
- Public assets: [public/codedex-bot-logo.gif](public/codedex-bot-logo.gif), [public/vite.svg](public/vite.svg)  
- Other assets: [src/assets/react.svg](src/assets/react.svg)

## Notes & tips

- This app uses the Spotify Client Credentials flow — it does not perform user authentication. Tokens expire; the current implementation fetches a token on mount.
- For production, do not embed client secrets in a public client. Use a backend to protect secrets and refresh tokens securely.
- UI uses React Bootstrap (see [package.json](package.json) dependencies).

## Troubleshooting

- If searches return empty or you get 401/403, verify your `VITE_CLIENT_ID` / `VITE_CLIENT_SECRET` values and that the token request succeeded.
- Check the browser console and network tab for Spotify API responses.

## Files in this workspace

[.env](.env)  
[.eslintrc.cjs](.eslintrc.cjs)  
[.gitignore](.gitignore)  
[index.html](index.html)  
[package.json](package.json)  
[vite.config.js](vite.config.js)  
[public/codedex-bot-logo.gif](public/codedex-bot-logo.gif)  
[public/vite.svg](public/vite.svg)  
[src/App.jsx](src/App.jsx)  
[src/App.css](src/App.css)