# Commit History
<img width="1289" height="647" alt="Screenshot 2026-04-29 at 22 06 18" src="https://github.com/user-attachments/assets/ac8f12d3-788a-442e-9bb8-ebef095884ab" />


# Issue Board
We did not keep an issue board for our project as this was done through our team's discussion board

# Major code files

## Client (React SPA)

### App entry / routing
- **`client/src/main.jsx`**: Boots React, wraps the app with providers (Router/Auth/Config/Workspace/Toasts), initializes client analytics.
- **`client/src/App.jsx`**: Defines SPA routes (`/dashboard`, `/projects`, `/explore`, `/inspiration`, `/settings`, etc.) and mounts the route listener for pageview analytics.
- **`client/src/components/AnalyticsRouteListener.jsx`**: Listens to route changes and sends GA4 pageviews.

### Pages
- **`client/src/pages/HomePage.jsx`**: Marketing/landing page entry.
- **`client/src/pages/SignInPage.jsx`**: Firebase sign-in UI (email/password + Google).
- **`client/src/pages/DashboardPage.jsx`**: Main “workspace” page—chat + uploads, calls generation/refine APIs, shows concept/blueprint/similar inspiration, supports reset + persistence via `useWorkspace`.
- **`client/src/pages/ProjectsPage.jsx`**: CRUD UI for saved projects (list/details/continue/delete/publish).
- **`client/src/pages/ExplorePage.jsx`**: Public feed for published projects; renders previews; continue-from-feed behavior.
- **`client/src/pages/InspirationPage.jsx`**: “Inspiration” workflow (select media → generate).
- **`client/src/pages/SettingsPage.jsx`**: Shows service configuration/connection status; connect flows (Google, Pinterest) and integration status.
- **`client/src/pages/PrivacyPolicyPage.jsx`**: Public privacy policy page.

### Components (UI)
- **`client/src/components/Navbar.jsx`**: Top navigation bar.
- **`client/src/components/ProtectedRoute.jsx`**: Guards routes behind auth.
- **`client/src/components/ChatBot.jsx`**: Chat UI for prompt/messages input.
- **`client/src/components/MediaUpload.jsx`**: Upload UI for images/audio.
- **`client/src/components/RoomConcept.jsx`**: Displays generated concept + featured image; includes “Download render”; shows progress UI when loading.
- **`client/src/components/GenerationProgressBar.jsx`**: Linear progress indicator during generation.
- **`client/src/components/BlueprintView.jsx`**: Renders structured blueprint (SVG + labels).
- **`client/src/components/SimilarInspiration.jsx`**: Shows “similar inspiration” results (Custom Search).
- **`client/src/components/ConfidenceScore.jsx`**: Displays confidence score UI for search results.
- **`client/src/components/ColorPalette.jsx`**: Renders color palette chips.
- **`client/src/components/AnalysisPanel.jsx`**: Shows image/audio analysis output panels.

### Hooks / services
- **`client/src/hooks/useAuth.jsx`**: Firebase auth context; stores/refreshes ID token; Google connect helpers (posts Google OAuth access token to server).
- **`client/src/hooks/useConfig.jsx`**: Fetches `/api/config` and exposes “configured?” flags to UI.
- **`client/src/hooks/useWorkspace.jsx`**: In-memory SPA state persistence across routes (dashboard/explore/etc.).
- **`client/src/services/api.js`**: Axios client + auth header wiring + normalized error handling; emits GA4 `api_error` events.
- **`client/src/services/analytics.js`**: GA4 init + helpers (`trackPageView`, `trackEvent`).
- **`client/src/services/firebase.js`**: Firebase Web SDK setup + Google provider scope configuration.
- **`client/src/index.css`**: Global styling (dark theme + UI utilities).

---

## Server (Express API + SPA hosting)

### Entrypoints
- **`server/server.js`**: Loads env/config and starts the Express server listening on `$PORT`.
- **`server/app.js`**: Express app factory—middleware setup (CORS/Helmet/body limits), mounts all `/api/*` routes, serves `server/public/` SPA.

### Routes (API surface)
- **`server/routes/config.js`**: `GET /api/config` public status snapshot (what’s configured).
- **`server/routes/auth.js`**: Auth bridge endpoints (store Google OAuth access token; Pinterest OAuth flow).
- **`server/routes/social.js`**: Social integrations (Google Photos, Pinterest boards/pins, YouTube).
- **`server/routes/media.js`**: Core generation endpoints (`/process`, `/process-url`, `/process-urls`, `/process-google-photos`, `/refine`).
- **`server/routes/gemini.js`**: Project CRUD endpoints (save/list/get/delete/publish).
- **`server/routes/explore.js`**: Public feed for published projects + preview render endpoint.
- **`server/routes/search.js`**: Proxied Custom Search endpoint.

### Services (external systems + core logic)
- **`server/services/geminiService.js`**: Vertex AI Gemini text wrapper (image/audio analysis, concept generation, refinement, model fallback).
- **`server/services/geminiFlashImageService.js`**: Vertex Gemini Flash Image render service (returns `data:` image URIs).
- **`server/services/firestoreService.js`**: Firestore abstraction (safe DB calls, projects CRUD, published feed denormalization, media cache, OAuth state storage).
- **`server/services/imageSearchService.js`**: Google Custom Search JSON API wrapper for similar inspiration.
- **`server/services/googlePhotosService.js`**: Google Photos Library API wrapper (albums/media listing).
- **`server/services/youtubeService.js`**: YouTube API wrapper (list videos).
- **`server/services/pinterestService.js`**: Pinterest API wrapper (boards/pins + OAuth token exchange).
- **`server/services/ga4Service.js`**: Server-side GA4 Measurement Protocol sender (optional).

### Middleware
- **`server/middleware/auth.js`**: Firebase ID token verification.
- **`server/middleware/validate.js`**: Request validation + SSRF protection helpers.
- **`server/middleware/sanitize.js`**: Input sanitization.
- **`server/middleware/rateLimiter.js`**: API rate limiting.
- **`server/middleware/requestLogging.js`**: Logs each `/api/*` request with timing.

### Utilities / config
- **`server/utils/logger.js`**: Structured logging + Cloud Logging integration; external API call logging with timings.
- **`server/utils/httpError.js`**: Unified error helpers (`sendError`, `asyncHandler`, etc.).
- **`server/utils/projectPayload.js`**: Sanitizes payload before Firestore storage (e.g., strips large `data:` URLs, normalizes undefined/null).
- **`server/utils/validators.js`**: MIME/size allowlists and shared validation constants.
- **`server/utils/sanitizer.js`**: Sanitization helpers.
- **`server/config/firebase.js`**: Firebase Admin initialization + Firestore instance caching.
- **`server/config/secrets.js`**: Reads env vars, determines “configured” status, exposes public status snapshot.

---

## Build / deploy
- **`client/build.mjs`**: esbuild pipeline bundling SPA into `server/public/`.
- **`client/scripts/env.mjs`**: Allowlisted client env loader + esbuild `define` mapping for `import.meta.env`.
- **`Dockerfile`**: Multi-stage build for Cloud Run (build client + run server serving `server/public/`).