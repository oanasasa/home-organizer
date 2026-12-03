# Home Organizer (prototype)

An early Next.js prototype of an app for organising a household. You register, pick your type of home (house or apartment), describe its rooms, and an admin can see every user who signed up.

> **Status:** an unfinished learning project from 2023, kept as a snapshot. The sign-up flow is a prototype: passwords are **not hashed**, so don't deploy it as is.

## What's in it

- **Next.js 13 App Router** pages: home, about, account, admin, select-home, rooms
- **Prisma + SQLite** with a `User` model and migrations
- **Register / log-in forms** with basic validation
- **A React context** that carries the chosen home type between steps
- **Tailwind CSS** for styling

## Run it

```bash
npm install
cp .env.example .env          # then fill in the values
npx prisma migrate dev        # creates the local SQLite database
npm run dev                   # http://localhost:3000
```

## Stack

Next.js 13 · React 18 · TypeScript · Prisma · SQLite · Tailwind CSS
