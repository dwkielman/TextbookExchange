# TextbookExchange

Textbook exchange site.

## Database

The application uses PostgreSQL 17 through DDEV and Prisma 7.

### Initial setup

From the repository root, run:

```powershell
ddev start
Copy-Item .\server\.env.example .\server\.env
ddev exec bash -lc "cd /var/www/html/server && npm ci"
ddev exec bash -lc "cd /var/www/html/server && npm run db:deploy"
ddev exec bash -lc "cd /var/www/html/server && npm run db:generate"
```

### Schema changes

When modifying `server/prisma/schema.prisma`, create a migration:

```powershell
ddev exec bash -lc "cd /var/www/html/server && npm run db:migrate -- --name describe-change"
```

Commit the updated schema, generated migration, and `server/package-lock.json` together.