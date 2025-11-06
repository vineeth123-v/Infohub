# InfoHub-Challenge (ByteXL)

This archive contains a ready-to-run full-stack project for the InfoHub assignment.

Structure:
- server/  => Node.js + Express backend (endpoints: /api/weather, /api/currency, /api/quote)
- client/  => React (Vite) frontend

Quick start (local):
1. Backend
   cd server
   npm install
   cp .env.example .env
   # add your OPENWEATHER_API_KEY in .env (optional)
   npm run dev

2. Frontend
   cd client
   npm install
   npm run dev

Notes:
- The Vite dev server proxies /api to http://localhost:3001 (see client/vite.config.js). This makes the frontend call `/api/...` without CORS issues.
- For production (Vercel etc.) you can deploy backend separately and set the client's API base accordingly.

Good luck with your ByteXL assignment! 🎯
