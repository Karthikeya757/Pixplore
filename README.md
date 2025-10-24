# PhotoN / Pixplore — README

Short description
- PhotoN (Pixplore) is a React frontend with an Express + MongoDB backend for uploading, tagging, sharing and managing photos (bin, favorites, locked folders, global feed).

Quick links (open files)
- Backend entry: [backend/server.js](backend/server.js)  
- Key backend routes:
  - Upload & tag generation: [`/api/save`, `/api/get`](backend/routes/UploadRoute.js) — [backend/routes/UploadRoute.js](backend/routes/UploadRoute.js)  
  - Photo endpoints & details: [`/api/bin/photo-details/:id`, `/api/global/photo-details/:id`](backend/routes/photoRoute.js) — [backend/routes/photoRoute.js](backend/routes/photoRoute.js)  
  - Global feed: [backend/routes/GlobalFeedRoute.js](backend/routes/GlobalFeedRoute.js)  
- Important models:
  - Upload model: [backend/models/UploadModel.js](backend/models/UploadModel.js)  
  - Global image model: [backend/models/GlobalImageUploadModel.js](backend/models/GlobalImageUploadModel.js)  
  - User model: [backend/models/UserUploadModel.js](backend/models/UserUploadModel.js)  
- Frontend entry / routing: [frontend/src/App.js](frontend/src/App.js)  
- Frontend UI pieces:
  - Grid & gallery: [frontend/src/components/Grid.js](frontend/src/components/Grid.js)  
  - Navbar: [frontend/src/components/Navbar/Navbar.js](frontend/src/components/Navbar/Navbar.js)  
  - Upload button / flow: [frontend/src/components/UploadButton.js](frontend/src/components/UploadButton.js)  
  - Login: [frontend/src/components/Login.js](frontend/src/components/Login.js)

Prerequisites
- Node.js (v16+ recommended)
- npm or yarn
- MongoDB running and reachable (set URI in backend/.env)

Setup — Backend
1. cd backend
2. Install dependencies:
   npm install
3. Create/update env:
   - [backend/.env](backend/.env) (ensure MONGO_URI and any other secrets are set)
4. Start server:
   npm start
   - Default port: 5001 (see [backend/server.js](backend/server.js))

Setup — Frontend
1. cd frontend
2. Install dependencies:
   npm install
3. Start dev server:
   npm start
   - React app runs on port 3000 by default and talks to backend at http://localhost:5001 (see API calls in [frontend/src/App.js](frontend/src/App.js) and components)

Useful endpoints (examples)
- Save uploaded image: POST /api/save — implemented in [backend/routes/UploadRoute.js](backend/routes/UploadRoute.js)
- Get user photos: GET /api/get?username=<username> — [backend/routes/UploadRoute.js](backend/routes/UploadRoute.js)
- Get bin photos: GET /api/get/bin?username=<username> — [backend/routes/ViewBinRoute.js](backend/routes/ViewBinRoute.js)
- Global feed list: GET /api/getGlobal — [backend/routes/GlobalFeedRoute.js](backend/routes/GlobalFeedRoute.js)
- Global photo details / like endpoints: [backend/routes/photoRoute.js](backend/routes/photoRoute.js)

Notes & tips
- Large base64 payloads: backend uses JSON body parsing with a 50mb limit in [backend/server.js](backend/server.js). Ensure client and server limits match.
- Tags: automatic tag generation uses Google Generative AI integration (see [backend/routes/UploadRoute.js](backend/routes/UploadRoute.js)).
- Routes are organized under `backend/routes/`; models are in `backend/models/`.
- Frontend components live under `frontend/src/components/` and import backend APIs directly with axios (search for `http://localhost:5001`).

Testing / dev workflow
- Start MongoDB locally (or use Atlas) and point MONGO_URI in [backend/.env](backend/.env).
- Run backend, then frontend. Use the UI to upload, view, and manage photos.
- Use browser devtools / network tab to inspect API requests.

Contributing
- Make PRs against main branch.
- Keep UI changes in `frontend/src/components/` and API changes in `backend/routes/`.

License
- Add a LICENSE file as needed.

If you want, I can:
- add a LICENSE,
- add npm start scripts to backend/frontend package.json,
- or generate a minimal .env.example.
