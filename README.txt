IDEAMAPPER

Collaborative mind-mapping semester project using React, ReactFlow,
Supabase Auth, Postgres and real-time channels.

My contribution: Firebase-to-Supabase migration, UI redesign, bug fixes,
authentication improvements and collaboration features.
Based on HiveMindMap: https://github.com/xCraftLab/HiveMindMap

Folders: client/ for React UI, server/ for the development server,
supabase/migrations/ for the exported database schema, docs/ for screenshots.

Install the root, client and server dependencies using npm ci --legacy-peer-deps.
Copy client/.env.example to client/.env.local and configure your own Supabase.
Apply the included database schema to a fresh development project after review.
Run npm run server and npm start in separate terminals at the repository root.
Build: npm run build

See README.md for complete setup, attribution and project limitations.
