<p align="center"><img src="https://cdn.jsdelivr.net/gh/Ajaysingh-2003/CivicLens@d81ca486ecd3a8c021eea7b666eef4c017300093/docs/logo.svg" alt="CivicLens" width="140"></p>

Report a pothole, a broken streetlight or a pile of garbage with one photo. CivicLens sorts the report with a vision model, catches duplicates, places it on a live map of your city, and lets the people who live there confirm it, so the issues that matter rise to the top. The mobile app is branded **Jantriva**.

![Python](https://cdn.jsdelivr.net/gh/Ajaysingh-2003/CivicLens@1c6edef705cdcb0ea7f98bac182b9682d5b33094/docs/badges/badge-python-3776ab.svg)
![FastAPI](https://cdn.jsdelivr.net/gh/Ajaysingh-2003/CivicLens@1c6edef705cdcb0ea7f98bac182b9682d5b33094/docs/badges/badge-fastapi-009688.svg)
![PostGIS](https://cdn.jsdelivr.net/gh/Ajaysingh-2003/CivicLens@1c6edef705cdcb0ea7f98bac182b9682d5b33094/docs/badges/badge-postgresql-postgis-4169e1.svg)
![PyTorch](https://cdn.jsdelivr.net/gh/Ajaysingh-2003/CivicLens@1c6edef705cdcb0ea7f98bac182b9682d5b33094/docs/badges/badge-clip-on-pytorch-ee4c2c.svg)
![Expo](https://cdn.jsdelivr.net/gh/Ajaysingh-2003/CivicLens@1c6edef705cdcb0ea7f98bac182b9682d5b33094/docs/badges/badge-expo-react-native-000020.svg)
![React](https://cdn.jsdelivr.net/gh/Ajaysingh-2003/CivicLens@1c6edef705cdcb0ea7f98bac182b9682d5b33094/docs/badges/badge-react-leaflet-20232a.svg)
![Supabase](https://cdn.jsdelivr.net/gh/Ajaysingh-2003/CivicLens@1c6edef705cdcb0ea7f98bac182b9682d5b33094/docs/badges/badge-supabase-auth-3fcf8e.svg)

## How a report travels

1. **Photo in, category out.** The app uploads the photo to `/issues/classify`. [CLIP](https://huggingface.co/openai/clip-vit-base-patch32) scores it zero-shot against every category in the database (`"A photo of a Pothole / Road Damage"`, …), so a new category is a new row, not a retrained model.
2. **Moderation in the same pass.** The same CLIP call also scores moderation labels: selfies, pets, food, screenshots and memes, explicit or violent images. If one of those wins, the report is refused with the reason, and the app explains why. Profile pictures go through their own safe-versus-unsafe check.
3. **Duplicate check.** Before submitting, the app asks whether the same category was already reported within 50 m. That is a PostGIS `ST_DistanceSphere` query, and the user sees the existing reports instead of filing a copy.
4. **Placed on the map.** On submit, the point is matched to its district with `ST_Contains` against GADM boundary polygons. An audit-log entry is written, the reporter earns a point, and up to 50 people in the same city get a push notification asking them to verify it.
5. **The community decides.** Net upvotes raise the priority from Low to Medium (10), High (50) and Critical (100). Comments pass a profanity filter. Spam reports are weighted by the reporter's level (1, 2, 4, 7 or 10), and a total weight of 15 rejects the issue automatically.
6. **Officials close the loop.** NGO and government admins can change the status of issues in their own city (Pending → Assigned → In progress → Resolved). Every change lands in an append-only history, and the reporter gets a push notification.

## Architecture

```mermaid
flowchart LR
    M["Mobile app<br/>Expo · React Native"] -->|REST + Supabase JWT| A["FastAPI"]
    W["Web dashboard<br/>React · Leaflet"] -->|REST| A
    M -. sign-up / sign-in .-> S["Supabase Auth"]
    A -->|verifies JWT via JWKS| S
    A --> DB[("PostgreSQL<br/>+ PostGIS")]
    A --> R[("Redis<br/>rate limits")]
    A --> O["Cloudflare R2<br/>images"]
    A --> C["CLIP ViT-B/32<br/>classify + moderate"]
    A --> P["Expo Push"]
```

- **AI:** CLIP ViT-B/32 through Hugging Face Transformers. The model loads in a background thread at startup, so the API is up before the weights are. Text embeddings for the label set are cached, so each request encodes one image, not the whole label list. Images are capped at 5 MB, JPEG or PNG, and downscaled to 500 px before inference.
- **Geo:** state and district boundaries from [GADM 4.1](https://gadm.org/) are stored as PostGIS polygons, which handle reverse-geocoding, city-wide alerts and city-scoped admin rights. The mobile feed shows issues within 5 km of the user.
- **Gamification:** points live in a ledger table (creating an issue, upvotes received), and levels are derived from points. Deleting an issue revokes every point it earned.
- **Protection:** per-IP rate limits on classifying, posting, voting, commenting, reporting and uploads (SlowAPI on Redis, falling back to memory), Supabase-issued JWTs verified against the project's JWKS, and city-scoped admin roles.

## Repository layout

```
backend/    FastAPI app (app/), Alembic migrations, seed scripts
  app/api/v1/endpoints/   issues, users, locations, departments, levels
  app/services/           issue, AI (CLIP), notifications, storage, users
mobile/     Expo app: reporting, nearby feed, issue details, profile, notifications
frontend/   React + Vite web dashboard with the Leaflet issue map
```

## Running it locally

You need Python 3.11+, Node 20+, a PostgreSQL database with the PostGIS extension, Redis, a Supabase project (for auth) and a Cloudflare R2 bucket (for images).

### Backend

```bash
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create `backend/.env`:

| Variable | What it is |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string; the database needs PostGIS |
| `SECRET_KEY` | Any long random string |
| `SUPABASE_URL` | Your Supabase project URL; used to fetch the JWKS |
| `REDIS_URL`, `REDIS_PASSWORD` | Redis for rate limiting (without it, limits fall back to memory) |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL` | Cloudflare R2 bucket for uploaded photos |
| `RESEND_API_KEY` | Optional: transactional email through Resend |

Then create the schema, seed the reference data and start the API:

```bash
alembic upgrade head
python scripts/seed_categories.py
python scripts/seed_levels.py
python seed_departments.py
python seed_locations_gadm.py      # see the note below
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

`seed_locations_gadm.py` reads the GADM 4.1 India shapefiles (`gadm41_IND_1.shp` for states, `gadm41_IND_2.shp` for districts). Download them from [gadm.org](https://gadm.org/download_country.html) and point the two paths in the script at them. The first classification request downloads the CLIP weights (about 600 MB) from Hugging Face.

### Mobile app

```bash
cd mobile
npm install
```

Create `mobile/.env` with your Supabase project's `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY`. Set `API_URL` in `src/services/api.ts` to your machine's LAN address (for example `http://192.168.1.8:8000/api/v1`), so that a phone on the same Wi-Fi can reach the API. Then:

```bash
npx expo start
```

Scan the QR code with Expo Go. Push notifications need a physical device.

### Web dashboard

```bash
cd frontend
npm install
npm run dev        # http://localhost:5173
```

## What's next

- Move the web dashboard to Supabase sign-in. It still calls the API's earlier `/login/access-token` and `/users/register` routes, which the mobile app no longer uses.
- Route issues to departments. The `departments` and `assignments` tables are in the schema, and the assignment API is still to be wired in.
- Add an `.env.example` and a Docker Compose file for PostGIS and Redis, so setup is one command.
