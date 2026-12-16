# PAR Map

One map, in a browser, showing where customers are and how long it's been since they last bought pellets.

Field teams needed to see customers, local agents and Area Circle boundaries on one map, but the data lived in spreadsheets. I tried Google Maps (too little control over imported data), Google Earth (hard to share safely) and QGIS (good output, but it only lived on my laptop). A Python script that generated KMZ files got closer, but it added more steps than it saved.

I needed one tool, in a browser, that anyone could open without installing anything.

So I built PAR Map.

> **Demo data:** the customer names in this repo are made up for demonstration.

---

## What it does

Open the app and you see Lusaka. Every customer is a dot on the map, coloured by their PAR status, which is how long it's been since their last pellet purchase:

- **Green**: ONTIME, bought recently
- **Yellow**: PAR 1-30, 1 to 30 days since the last purchase
- **Orange**: PAR 31-60
- **Red**: PAR 61-90
- **Dark red**: PAR 90+, more than 90 days. The field team visits these customers first.

From there you can:

- **Filter** by PAR status, with a live count of customers in each group
- **Search** by contract reference, name or phone number. A single match flies the map to that customer.
- **See Area Circle boundaries and buffer circles** on the same map, grouped by team
- **Upload a new PAR CSV each week** and the map updates for everyone. No Excel files emailed around.

Signing in as an admin unlocks the **admin dashboard**, where you can upload boundary layers (KMZ, KML or GeoJSON), generate buffer circles from a CSV of points, manage teams and refresh the weekly customer data.

---

## Running locally

```bash
git clone <this-repo>
cd PAR-Map
npm install
cp .env.example .env.local   # fill in the values below
npm run dev                  # http://localhost:3000, redirects to /map
```

## Deploying

Built for Vercel: connect the repo, add the four environment variables, and every push to `main` deploys.

---

## How sign-in and access work

The map is public. Only `/admin` needs a login (email and password, or Google, through Supabase Auth). Admin access is checked three times:

1. **`middleware.ts`** runs before `/admin` loads. No session, so it redirects to `/login`.
2. **`admin.tsx`** (through `useAuth`) loads your `profiles.role` and only shows the dashboard to `admin`.
3. **`/api/customers/sync` and `/api/customers/clear`** verify your login token on the server and check `role = 'admin'` before touching any data.

The first two only decide which page you see. The third is the real lock: customer data is only ever written from the server, using the service-role key, which never reaches the browser.

---

## Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (Pages Router) |
| Database | Supabase (PostgreSQL, Auth, Storage, Row Level Security) |
| Map | Leaflet + React-Leaflet, Mapbox tiles, canvas renderer |
| File parsing | PapaParse (CSV), JSZip (KMZ) |
| Deployment | Vercel |

---

## What I learned building this

Some bugs took real time to track down: Leaflet crashing the server build, a login check firing before the session was ready, and a service-role key that could have ended up in the browser. The full write-up, in plain English, is in [`BUG_LOG.md`](./BUG_LOG.md).

---

## Project structure

```
src/
├── components/
│   ├── Map.tsx               # Leaflet map, client-only, canvas renderer
│   ├── PopupCard.tsx         # Customer detail card
│   ├── OnboardingGuide.tsx   # First-time admin walkthrough
│   └── NavIcons.tsx, icons.tsx
├── lib/
│   ├── supabase.ts           # Browser Supabase client (one shared instance)
│   ├── supabaseAdmin.ts      # Service-role client, refuses to run in the browser
│   ├── useAuth.ts            # Current user, profile, isAdmin
│   ├── customerService.ts    # CSV mapping, fetch customers, call sync/clear APIs
│   └── layerService.ts       # Boundary and buffer layers
├── pages/
│   ├── map.tsx               # The map (home page)
│   ├── admin.tsx             # Admin dashboard
│   ├── login.tsx, register.tsx, forgot-password.tsx
│   ├── auth/callback.tsx     # Google sign-in redirect
│   └── api/customers/
│       ├── sync.ts           # Replace customer data (admin only, server side)
│       └── clear.ts          # Delete customer data (admin only, server side)
├── middleware.ts             # Session check before /admin
├── types/par.ts              # Customer types, PAR colours, counts
└── utils/
    ├── kmzParser.ts          # KMZ/KML to GeoJSON
    └── parHelpers.ts         # Marker colour and size
supabase/migrations/          # Layer, buffer and team tables, storage policies
```

---

## Environment variables

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_MAPBOX_TOKEN=
SUPABASE_SERVICE_ROLE_KEY=    # server only, used by src/lib/supabaseAdmin.ts
```

The three `NEXT_PUBLIC_` values end up in the browser, which is expected. The service-role key must only be used on the server. See `BUG_LOG.md` for why.

---

## Known gaps

- The map is public, and the layer, buffer and team tables accept writes from anyone with the public key. The next step is admin-only write policies and a login for the map.
- Customer counts and search run in the browser. For much larger data, they should move into SQL.
- There are no automated tests yet.
