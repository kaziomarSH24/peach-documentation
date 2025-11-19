<h1 align="center">PeachApp</h1>
<p align="center">Real-time matching, private chat, notifications and active status powered by Laravel 11, Sanctum/JWT and Socket.IO.</p>

## Table of Contents
1. Overview
2. Tech Stack
3. Requirements
4. Quick Start
5. Detailed Setup
6. Environment Configuration
7. Running Services
8. Real-Time Chat / Socket.IO
9. Common Commands
10. Production Deployment
11. Troubleshooting
12. License

---
## 1. Overview
PeachApp is a real-time application featuring:
- User profiles & matching
- Private and group chat (Socket.IO)
- Push / in-app notifications (FCM / queued jobs)
- Live active status updates via socket events

The Node `server.js` Socket.IO server manages user connections, room joins, message relays, and calls the Laravel API to update user status.

## 2. Tech Stack
- Backend: Laravel 11 (PHP 8.2+)
- Authentication: Sanctum + `tymon/jwt-auth`
- Realtime: Socket.IO (Express + HTTP server)
- Queue / Jobs: Database queue driver
- Notifications: FCM (via `laravel-notification-channels/fcm`)

## 3. Requirements
- PHP >= 8.2
- Composer
- Node.js >= 18.x & npm
- MySQL / MariaDB
- Git

Optional:
- `nodemon` for auto-restarting the socket server
- Supervisor or systemd for production queue workers
- `pm2` for managing the Node process

## 4. Quick Start
```bash
git clone https://github.com/kaziomarSH24/PeachApp.git
cd PeachApp
cp .env.example .env       # Windows: copy .env.example .env
composer install
php artisan key:generate
php artisan jwt:secret      # Generates JWT_SECRET into .env
npm install
php artisan migrate --seed  # If seeders exist and you want sample data
```

## 5. Detailed Setup
1. Clone repository and create `.env` from `.env.example`.
2. Configure database: `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`.
3. Generate app key: `php artisan key:generate`.
4. Generate JWT secret: `php artisan jwt:secret` (only once; stored in `.env`).
5. Ensure queue tables: if using `database` driver run `php artisan queue:table && php artisan migrate`.
6. Add FCM server key in `.env` if using push notifications (`FCM_SERVER_KEY`).
7. Install frontend dependencies: `npm install` then `npm run dev` for Vite + Tailwind.
8. Start Socket.IO server: `node server.js` (or add an npm script).

### Customizing Server IP / Port
Default in `server.js`: IP `10.10.10.55`, port `3000`. For local development you can change:
```js
server.listen(3000, "127.0.0.1", () => {
  console.log("Server running on http://127.0.0.1:3000");
});
const baseUrl = "http://127.0.0.1:8000/api"; // Laravel default serve port
```
Match `baseUrl` to your Laravel API host/port.

## 6. Environment Configuration
Primary variables (replace placeholders with real values):
```
APP_NAME=PeachApp
APP_ENV=local
APP_KEY=base64:...
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=peachapp
DB_USERNAME=root
DB_PASSWORD=secret

CACHE_DRIVER=file
QUEUE_CONNECTION=database
SESSION_DRIVER=file
SESSION_LIFETIME=120

SANCTUM_STATEFUL_DOMAINS=127.0.0.1:8000
JWT_SECRET=generated_jwt_secret_here

FCM_SERVER_KEY=your_fcm_server_key_here
```

## Email / Google SMTP Setup
To send emails from PeachApp you can use Gmail / Google Workspace SMTP. The recommended approach for Google accounts is to enable 2‑factor authentication and create an App Password specifically for your application. Do NOT use your regular account password.

Add the following variables to your `.env` (example):
```
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your_app_password_here   # Use Google App Password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your-email@gmail.com
MAIL_FROM_NAME="${APP_NAME}"
```

Steps for Google App Password (recommended):
1. Ensure your Google account has 2-Step Verification enabled: https://myaccount.google.com/security
2. Go to App Passwords: https://myaccount.google.com/apppasswords
3. Create an App Password for "Mail" or for "Other (Custom name)" and copy the 16-character password.
4. Use that App Password as `MAIL_PASSWORD` in your `.env`.

Notes and alternatives:
- For Google Workspace accounts your GSuite admin may need to allow SMTP relay or create app passwords for the user account. Contact your admin if you cannot create app passwords.
- Older "Less secure app access" is deprecated and not recommended.

Testing email delivery locally:
- Quick test with Tinker:
```bash
php artisan tinker
>>> use Illuminate\\Support\\Facades\\Mail;
>>> Mail::raw('This is a test email', function($m){ $m->to('recipient@example.com')->subject('PeachApp test'); });
```
- If your mailer is queued make sure `php artisan queue:work` is running.
- Check `storage/logs/laravel.log` for any mail errors and verify Gmail's "Sent" folder for outbound messages.

If you prefer not to use a real Google account during development, consider using a mail catcher service like Mailtrap, Mailhog or MailHog (local) and set `MAIL_HOST` and other variables accordingly.


## 7. Running Services
Individually:
```bash
php artisan serve          # Laravel API (default port 8000)
php artisan queue:work     # Queue worker
npm run dev                # Vite + Tailwind
node server.js             # Socket.IO server
```
All together using Composer script:
```bash
composer run dev
```
`composer.json` `dev` script runs: PHP server + queue listener + log tail (`pail`) + Vite. To include the socket server concurrently you can extend the script (example provided below in suggestions section).

## 8. Real-Time Chat / Socket.IO
### Event Flow
- Client connects ⇒ emit `login` (updates active status via API call)
- Join private room ⇒ emit `joinRoom` with `{ userId, receiverId }` ⇒ room id composed by sorting both IDs and joining with a dash
- Send private message ⇒ emit `send_message`; server broadcasts `receive_message` (payload contains `conversation_id`)
- Join group ⇒ emit `joinGroup`
- Send group message ⇒ emit `sendGroupMessage`; server broadcasts `receiveGroupMessage`

### Client Example (ESM / Vite)
```js
import { io } from "socket.io-client";
const socket = io("http://127.0.0.1:3000", { transports: ["websocket"] });

socket.emit("login", { userId: 15 });
socket.emit("joinRoom", { userId: 15, receiverId: 27 });

socket.on("receive_message", (data) => {
  console.log("New message payload", data);
});

function sendMessage(conversationId, text) {
  socket.emit("send_message", {
    userId: 15,
    receiverId: 27,
    conversation_id: conversationId,
    message: text,
  });
}
```

### Group Example
```js
socket.emit("joinGroup", { userId: 15, groupId: "group-abc" });
socket.emit("sendGroupMessage", { groupId: "group-abc", userId: 15, message: "Hello" });
socket.on("receiveGroupMessage", (msg) => console.log(msg));
```

## 9. Common Commands
```bash
php artisan migrate:fresh --seed   # Reset DB and run seeders
php artisan tinker                 # Interactive REPL
php artisan queue:retry all        # Retry all failed jobs
php artisan optimize               # Cache config/routes/views
npm run build                      # Production asset build
```

## 10. Production Deployment
1. Set `APP_ENV=production` and `APP_DEBUG=false`.
2. Build assets: `npm run build` (outputs to `public/build`).
3. Run queue worker under Supervisor/systemd: `php artisan queue:work --sleep=3 --tries=3 --max-time=3600`.
4. Keep Socket.IO alive with `pm2` or systemd: `pm2 start server.js --name peach-socket`.
5. Enable HTTPS (reverse proxy e.g. Nginx) and configure CORS origins properly.
6. Regularly rotate JWT secret only if you invalidate existing tokens.

## 11. Troubleshooting
| Issue | Cause | Fix |
|-------|-------|-----|
| Cannot connect to socket | Wrong IP/Port | Change IP in `server.js` to `127.0.0.1` locally |
| Invalid JWT token | `JWT_SECRET` missing | Run `php artisan jwt:secret` |
| Queue jobs not processing | Worker not started | Start `php artisan queue:work` |
| Tailwind classes not applying | Dev server not running | Restart `npm run dev` |
| Active status not updating | Incorrect `baseUrl` | Set `baseUrl` in `server.js` to your API host |

## 12. License
Open-sourced under the MIT license. See: [MIT](https://opensource.org/licenses/MIT).

---
If you would like tests, CI integration, or extended API docs added next, let me know. ✅
