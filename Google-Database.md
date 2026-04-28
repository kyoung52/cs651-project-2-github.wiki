# Firestore (Google Database) Setup + Data Model

## Part 1 — Firestore setup and structure of stored data

### Why Firestore
Roomify uses **Google Cloud Firestore** (via the Firebase Admin SDK on the server) because it provides:
- Document storage for user projects (CRUD)
- Simple per-user access patterns
- A scalable public feed pattern (denormalized collection)
- A lightweight cache for expensive AI media analyses

### How Firestore is initialized
- Server uses Firebase Admin and Firestore from: **`server/config/firebase.js`**
- All Firestore calls go through a safety wrapper: **`safeDb()`** in **`server/services/firestoreService.js`**
  - If Firebase Admin credentials are missing/unavailable, the app returns a safe fallback instead of crashing.

### Collections and document structure

#### 1) `users/{uid}/projects/{projectId}`
**Purpose:** Stores each signed-in user’s saved Roomify projects.

Created by:
- `saveProject(uid, name, payload)` in **`server/services/firestoreService.js`**

Example fields:
- `name`: project name (string)
- `payload`: main data blob (object)
  - `payload.concept`: generated concept JSON (title, description, palette, keywords, blueprint, etc.)
  - `payload.regen`: regeneration context (seed + prompt + analyses metadata)
- `ownerUid`: uid (string)
- `ownerName`: optional display name (nullable)
- `published`: boolean
- `publishedAt`: ISO string or null
- `createdAt`: ISO string

Notes:
- Before saving, payload is sanitized to avoid Firestore document size issues and forbidden values:
  - `sanitizeProjectPayloadForStorage()` in **`server/utils/projectPayload.js`**
  - Strips large `data:` URLs and normalizes `undefined` values.

#### 2) `publishedProjects/{ownerUid}_{projectId}`
**Purpose:** Public Explore feed (denormalized snapshot for efficient queries).

Written by:
- `setProjectPublished(uid, projectId, published)` in **`server/services/firestoreService.js`**
  - When published: writes/updates the feed document
  - When unpublished: deletes the feed document

Example fields:
- `ownerUid`: uid of owner
- `projectId`: original project ID
- `name`, `createdAt`, `publishedAt`
- `payload`: snapshot of the same `payload` stored in the user project

Why denormalized:
- Enables a simple query:
  - `orderBy('publishedAt','desc').limit(n)`
- Avoids cross-user subcollection queries and composite index complexity.

#### 3) `mediaCache/{hash}`
**Purpose:** Cache of expensive AI analysis results (image/audio) keyed by SHA-256 hash.

Read/write by:
- `getMediaCache(hash)`
- `setMediaCache(hash, data)`
in **`server/services/firestoreService.js`**

Fields:
- `type`: `"image"` or `"audio"`
- `mimeType`
- `analysis`: JSON analysis output from Gemini
- `updatedAt`: ISO timestamp

Used by:
- Media processing endpoints in **`server/routes/media.js`**
- Prevents re-analyzing the same media repeatedly.

#### 4) `generations/{autoId}`
**Purpose:** Optional analytics / logging of generations (non-critical).

Written by:
- `saveGeneration(uid, data)` in **`server/services/firestoreService.js`**
Triggered by:
- `POST /api/gemini/log-generation` in **`server/routes/gemini.js`**

Fields:
- `uid`
- `concept` (or other analytics payload)
- `createdAt`

#### 5) `oauthStates/{stateId}`
**Purpose:** Short-lived OAuth state storage for Pinterest connect flow.

Read/write by:
- `setOAuthState(stateId, uid)`
- `getOAuthState(stateId)`
- `deleteOAuthState(stateId)`
in **`server/services/firestoreService.js`**

Fields:
- `uid`
- `createdAt` (ms timestamp)

TTL behavior:
- Enforced in code (10-minute window), with a local in-memory fallback for dev.

---

## Part 2 — How data is added/updated/removed and the queries used

### A) Saving a project (Create)
**User action:** On Dashboard, user saves a concept as a project.

**Client call:**
- `POST /api/gemini/save-project`

**Server route:**
- `server/routes/gemini.js` → `POST /save-project`

**Server write:**
- `server/services/firestoreService.js` → `saveProject(uid, name, payload)`

**Firestore query/write:**
- `db.collection('users').doc(uid).collection('projects').add({...})`

---

### B) Listing projects (Read list)
**User action:** Open Projects page.

**Client call:**
- `GET /api/gemini/projects`

**Server route:**
- `server/routes/gemini.js` → `GET /projects`

**Server read:**
- `listProjects(uid)` in `server/services/firestoreService.js`

**Firestore query:**
- `db.collection('users').doc(uid).collection('projects').limit(50).get()`

Notes:
- The list is sorted by `createdAt` in application code after retrieval.

---

### C) Viewing a single project (Read one)
**User action:** Click “Details” on a project.

**Client call:**
- `GET /api/gemini/projects/:id`

**Server route:**
- `server/routes/gemini.js` → `GET /projects/:id`

**Server read:**
- `getProject(uid, projectId)` in `server/services/firestoreService.js`

**Firestore query:**
- `db.collection('users').doc(uid).collection('projects').doc(projectId).get()`

---

### D) Deleting a project (Delete)
**User action:** Delete a project in Projects page.

**Client call:**
- `DELETE /api/gemini/projects/:id`

**Server route:**
- `server/routes/gemini.js` → `DELETE /projects/:id`

**Server delete:**
- `deleteProject(uid, projectId)` in `server/services/firestoreService.js`

**Firestore writes:**
- Delete private project doc:
  - `db.collection('users').doc(uid).collection('projects').doc(projectId).delete()`
- Best-effort delete public feed doc:
  - `db.collection('publishedProjects').doc('${uid}_${projectId}').delete()`

---

### E) Publishing / Unpublishing a project (Update + denormalized write)
**User action:** Click Publish/Unpublish in Projects page.

**Client call:**
- `POST /api/gemini/projects/:id/publish` with `{ published: true|false }`

**Server route:**
- `server/routes/gemini.js` → `POST /projects/:id/publish`

**Server update:**
- `setProjectPublished(uid, projectId, published)` in `server/services/firestoreService.js`

**Firestore writes:**
1) Update the user project doc:
- `ref.set({ published, publishedAt }, { merge: true })`

2) Write/delete the feed doc:
- If publishing:
  - `db.collection('publishedProjects').doc('${uid}_${projectId}').set({...snapshot...}, { merge: true })`
- If unpublishing:
  - `db.collection('publishedProjects').doc('${uid}_${projectId}').delete()`

---

### F) Explore feed (Read public list)
**User action:** Open Explore page.

**Client call:**
- `GET /api/explore/feed`

**Server route:**
- `server/routes/explore.js` → `GET /feed`

**Server read:**
- `listPublishedProjects(limit)` in `server/services/firestoreService.js`

**Firestore query:**
- `db.collection('publishedProjects').orderBy('publishedAt','desc').limit(limit).get()`

---

### G) Explore preview render (Read one feed doc + AI render)
**User action:** Click “Render preview” on a published card.

**Client call:**
- `POST /api/explore/render` with `{ ownerUid, projectId }`

**Server route:**
- `server/routes/explore.js` → `POST /render`

**Server read:**
- `getPublishedProject(ownerUid, projectId)` in `server/services/firestoreService.js`

**Firestore query:**
- `db.collection('publishedProjects').doc('${ownerUid}_${projectId}').get()`

Then the server uses the saved `payload.regen` context to generate an image preview (Vertex AI), without writing back to Firestore.

---

### H) Media analysis cache usage (Read/write cache)
**User action:** Upload images/audio and generate/refine.

**Server file processing:**
- `server/routes/media.js` calculates a SHA-256 hash per file and calls:

**Firestore queries:**
- Read cache:
  - `db.collection('mediaCache').doc(hash).get()`
- Write cache:
  - `db.collection('mediaCache').doc(hash).set({...analysis...})`

This reduces repeat Vertex AI analysis calls for the same media.

---