# Web Source Extractor

A small Node.js/Express app for viewing publicly accessible HTML and metadata and enumerating linked assets. It deliberately blocks private-network targets, redirects, and oversized responses.

## Run
1. Install Node.js 18+.
2. In this folder, run `npm install`.
3. Run `npm start`.
4. Open `http://localhost:3000`.

Only public, accessible page source is retrieved. This tool does not bypass authentication, server-side code, or website access controls.
