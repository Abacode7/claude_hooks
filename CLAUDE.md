# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

E-commerce data utilities project providing query functions for a SQLite database. Uses TypeScript with ES modules.

## Development Commands

```bash
npm run setup          # Install dependencies and initialize
npx tsx src/main.ts    # Run the main entry point
npx tsx <file.ts>      # Run any TypeScript file directly
```

## Database Schema

See `src/schema.ts` for complete table definitions. Key tables: customers, addresses, products, categories, inventory, warehouses, orders, order_items, reviews, promotions, customer_segments, customer_activity_log.

## Writing Queries

All query functions use async/await with the `sqlite` package (Promise-based wrapper):

```typescript
import { Database } from "sqlite";

// Single record - use db.get()
export async function getCustomerByEmail(db: Database, email: string): Promise<any> {
  const query = `SELECT * FROM customers WHERE email = ?`;
  return await db.get(query, [email]);
}

// Multiple records - use db.all()
export async function fetchActiveCustomers(db: Database): Promise<any[]> {
  const query = `SELECT * FROM customers WHERE status = 'active'`;
  return await db.all(query);
}
```

## Hooks

Two hooks run automatically:

1. **TypeScript type checking** (`hooks/tsc.js`) - Runs after editing `.ts/.tsx` files, blocks on type errors
2. **Query duplication detection** (`hooks/query_hook.js`) - Reviews changes to `src/queries/` to prevent duplicate query functions

## Critical Guidance

- **All database queries must be written in `./src/queries/`** - this is enforced by project hooks
- Always use parameterized queries (`?` placeholders) to prevent SQL injection
- Check existing query functions before adding new ones to avoid duplication
