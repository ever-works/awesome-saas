## Overview

ReviveDB backs up managed Postgres databases and Supabase projects and keeps the copies outside the provider. Each database backup is restored into a clean database and compared with the source.

## Features

- Postgres 14 to 18 on Neon, Railway, Render and Prisma, or any server that accepts a connection string
- For Supabase: database, Auth users, Storage files and Edge Functions
- Connects with a read-only user (Prisma Postgres has none, so it takes a connection string of its own there)
- Restore into a database you choose, or download the pg_dump file
- General Supabase project settings and secret values are not copied

## Pricing

- Free: one personal, non-commercial project, up to 1 GB, weekly backups, 4 kept
- Pro: 15 EUR a month for 3 projects and 20 GB, daily backups, 50 kept
- Team: 39 EUR a month for 10 projects and 100 GB, daily backups, 100 kept, hourly backups as a paid add-on

## Links

- Website: <https://revivedb.dev/>
- Postgres backups: <https://revivedb.dev/postgres-backup>
- Pricing: <https://revivedb.dev/pricing>

## Listed in

- [Awesome Managed Databases](https://managed-databases.ever.works/item/revivedb)
