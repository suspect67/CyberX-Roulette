# CYBERX Roulette 1.2
Node.js 20+. Start: npm start. Port 3000 (or PORT).
BotHost environment variables: BOT_TOKEN (existing Telegram bot token; never commit), LOG_CHAT_ID (negative group ID), DATA_DIR (persistent mounted directory, e.g. /app/data).
Upload files to existing GitHub repository root and redeploy. Add bot to private log group with permission to send messages. Open via Telegram Mini App, not ordinary browser. Logs are stored in spins.jsonl; pending Telegram messages retry every 30 seconds. Delivery is at-least-once; a duplicate log is possible after a crash. Use a single server instance with persistent storage. No payment verification or automatic LANGAME credit. Existing prize eligibility rules remain manual.
