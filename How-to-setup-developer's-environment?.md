# What's needed
- MySQL database
- Node.js with version > 16

# Steps to set up
1. Clone the repository:
```
git clone https://github.com/hyter99/AI_22-23_L1.git
```

2. Install dependencies:
```
npm ci
```

3. Duplicate file .env.example in the root, rename it to .env and fill in the blanks.

4. Run command to setup Prisma:

```
npx prisma db push
```

# Start development

Backend:
```
npm run start:dev
```

Frontend:
```
npm run start:vite
```