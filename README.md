# ideaMapper

A collaborative mind-mapping web app built with React, ReactFlow and Supabase. Users can create and save maps, edit connected nodes and work together through real-time channels.

## My contribution

This University of Haifa semester project builds on [HiveMindMap](https://github.com/xCraftLab/HiveMindMap). My work focused on migrating Firebase functionality to Supabase, redesigning the interface, fixing bugs and extending authentication and collaboration. The original project and team contributions remain credited.

## Features

- Email/password, magic-link and provider sign-in flows, with password recovery.
- Dashboard for creating, renaming, duplicating and deleting saved maps.
- Node/edge editing, canvas customization and a minimap.
- Supabase Broadcast channels for collaboration and cursor updates.
- Participants, map ownership and database access policies.
- Light/dark interfaces and plan-limit UI. Payment processing is not implemented.

[View project screenshots](docs/screenshots.md). The existing [setup demonstration](https://github.com/user-attachments/assets/68bbaec1-5062-457c-93e4-39e7b8d68137) shows the earlier setup flow; follow the written instructions below for the current file paths.

## Project structure

| Path | Purpose |
| --- | --- |
| `client/src/components/` | Authentication, dashboard, map editor and shared UI |
| `client/src/styles/` | Component styles |
| `client/src/supabaseClient.js` | Supabase browser client |
| `server/` | Retained Express/Socket.IO development server |
| `supabase/migrations/20251108125130_remote_schema.sql` | Exported database schema and policies |
| `scripts/` | Legacy Firebase template import utility |
| `docs/screenshots.md` | Original screenshots |

## Setup

Use Node.js with npm and a Supabase project you control. The browser client is a Create React App application.

```bash
git clone https://github.com/MisterMassad/ideaMapper.git
cd ideaMapper
npm ci --legacy-peer-deps
npm --prefix client ci --legacy-peer-deps
npm --prefix server ci --legacy-peer-deps
```

The root package contains shared dependencies used by the client. Install both the root and client packages. The legacy peer-dependency option accommodates the existing React 19/react-scripts dependency combination without upgrading the project.

1. Create a fresh Supabase development project.
2. Review and apply `supabase/migrations/20251108125130_remote_schema.sql` to that project. It is a schema export, not a seed dataset; adapt project-specific roles/extensions if required.
3. Copy `client/.env.example` to `client/.env.local` and set your Supabase URL and browser publishable/anon key.
4. Configure your Supabase Auth redirect URLs for your local client origin. Provider sign-in also requires configuring that provider in your own Supabase project. Review Storage bucket setup if using avatar uploads.
5. Start the services in separate terminals:

```bash
# Terminal 1, repository root
npm run server

# Terminal 2, repository root
npm start
```

The development server uses port 5000. The React development server normally opens on port 3000. Restart the client after changing environment variables.

```bash
npm run build
```

The production client build is written to `client/build/`. Live authentication, database policies, storage and multi-user collaboration require a configured Supabase project and separate end-to-end verification.

## Configuration and retained legacy code

Only a browser publishable/anon key belongs in the client; do not use a Supabase service-role key there. Client environment variables are embedded in the browser bundle. Access control must be enforced by database policies.

`server/`, the original Firebase client module and `scripts/uploadTemplates.js` remain for project history and compatibility. The import utility is not part of the Supabase setup and expects the original external Firebase credentials. `UpdatedMapEditor.jsx` is a distinct retained editor version; the active app route uses `MapEditor.jsx`.

See `README.txt` for a brief plain-text overview.
