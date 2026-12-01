<h1>AFX TELEGRAM BOT MANAGER</h1>

A premium, mobile-first, static Telegram bot management dashboard developed by AFX Tech.

## Features

- Telegram `getMe`, `sendMessage`, and `getUpdates` API integration
- Bot and chat connection validation
- HTML/plain-text message composer and preview
- Local command, welcome-message, chat, settings, and activity management
- Update polling with duplicate and concurrent-loop prevention
- Responsive sidebar and mobile layout
- LocalStorage-only persistence
- Dark/light modes and toast notifications

## Deployment

This project has no build step and can be deployed directly:

1. **GitHub Pages:** Enable Pages on the repository and select the `main` branch / root folder.
2. **Netlify:** Add the repository and use an empty build command with the publish directory set to `.`.
3. **Cloudflare Pages:** Create a project, connect the repository, and deploy with no build command and the project directory set to `/`.

You may also open `index.html` directly. Telegram API browser requests require a secure or compatible origin and may depend on the bot API/CORS and your browser environment.

## Usage

1. Open **Bot Connection**.
2. Enter a Telegram bot token and a valid Chat ID.
3. Choose **Connect Bot**. The app calls Telegram's `getMe` API.
4. Use **Test Connection** to verify chat access with Telegram's API. It sends no message.
5. Open **Update Monitor** to start polling.

## Server limitations

Telegram bot commands and welcome messages are processed only while this static app is open and Update Monitoring is running. Keeping custom commands or welcome messages active 24/7 requires a server-side bot or hosted webhook service.

Telegram long polling cannot run simultaneously with an active webhook. If Telegram reports a webhook conflict, remove or replace the webhook using a server-side API/hosting service.

## Security

- Bot tokens are only used in direct Telegram Bot API requests.
- Token storage is disabled by default.
- Browser LocalStorage is not a secure secret vault.
- No analytics, tracking, backend, database, Firebase, or third-party API is used.
- Do not share screenshots or exports containing a token.

## Footer

Developed by AFX Tech  
Version 1.0
