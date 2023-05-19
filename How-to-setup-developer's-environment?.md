# What's needed
- [Database suppported by prisma](https://www.prisma.io/docs/reference/database-reference/supported-databases) (MySQL, Postgres, SQL Server etc.)
- [Node.js](https://nodejs.org/en/) with version > 16

# Steps to set up
# 1. Clone the repository:
```
git clone https://github.com/hyter99/AI_22-23_L1.git
```

# 2. Install dependencies:
```
cd AI_22-23-L1
npm ci
```

# 3. Duplicate file .env.example in the root, rename it to .env and fill in the blanks.

# 4. Change provider field in file ./prisma/schema.prisma to the provider you've selected. 
Available providers:
```
postgresql, mysql, sqlite, sqlserver, mongodb, cockroachdb
```
# 5. (Optionally when migration isn't done yet) Generate migration file:

```
prisma migrate dev --create-only --name <name_of_migration>
```
Where **name_of_migration** is custom string which content should correspond to changes made to model.

### Note:
 if **--create-only** option is ommited, migration will be created and immediately applied to existing database.

# 6. Run command to setup Prisma by using migrations:
```
npx prisma migrate dev
```
or
```
npx prisma migrate deploy
```
### Note:
 command with **dev** is safer than command with **deploy** ending (the second one doesn't check previous migration and database integrity - it just forces the migration to be performed).

# 7. Generate prisma client:
```
npx prisma generate
```

## Optionally:
- Reset prisma migration (when there was new migration and we want to reset data in DB)
```
npx prisma migrate reset
```
- Apply seed.ts file
```
npx prisma db seed
```

# Command to create models in **schema.prisma** file from existing database schema:
```
npx prisma db pull
```

### Note:
 all models inside **schema.prisma** file should be removed before running this command. There should be only specified **datasource db** object (with proper database type and connection string).
# Start development

### Backend:
```
npm run start:dev
```

### Frontend:
```
npm run start:vite
```