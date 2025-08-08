# Project Memory

## Project Setup
- Next.js 15.4.6 with TypeScript and Tailwind CSS
- SQLite database using @libsql/client
- Drizzle ORM configured with users table
- Development server runs on http://localhost:3000

## Database Schema
- Users table: id (primary), name, email (unique), createdAt
- Database file: sqlite.db
- Migrations in drizzle/ folder

## Available Scripts
- `npm run dev` - Start development server with Turbopack
- `npm run db:generate` - Generate database migrations
- `npm run db:migrate` - Apply database migrations

## File Structure
- Database schema: `src/lib/schema.ts`
- Database connection: `src/lib/db.ts`
- Drizzle config: `drizzle.config.ts`