# E-commerce Query Utilities

A TypeScript project providing reusable query functions for an e-commerce SQLite database. Designed for use with Claude Code, featuring automated hooks for type checking and code quality.

## Features

- Pre-built query functions for common e-commerce operations
- SQLite database with a comprehensive e-commerce schema
- TypeScript with ES modules
- Claude Code hooks for automated type checking
- Parameterized queries for SQL injection prevention

## Installation

```bash
npm run setup
```

This installs dependencies and initializes the project.

## Usage

```bash
# Run the main entry point
npx tsx src/main.ts

# Run any TypeScript file directly
npx tsx <file.ts>
```

## Project Structure

```
.
├── src/
│   ├── main.ts           # Entry point
│   ├── schema.ts         # Database schema definitions
│   └── queries/          # Query modules
│       ├── customer_queries.ts
│       ├── order_queries.ts
│       ├── product_queries.ts
│       ├── inventory_queries.ts
│       ├── review_queries.ts
│       ├── promotion_queries.ts
│       ├── shipping_queries.ts
│       └── analytics_queries.ts
├── hooks/                # Claude Code hooks
│   ├── tsc.js           # TypeScript type checking
│   ├── read_hook.js     # Blocks .env file access
│   └── query_hook.js    # Query duplication detection
└── .claude/             # Claude Code configuration
```

## Database Schema

The database includes 12 tables for a full e-commerce system:

| Table                   | Description                             |
| ----------------------- | --------------------------------------- |
| `customers`             | Customer accounts with status tracking  |
| `addresses`             | Billing and shipping addresses          |
| `categories`            | Product categories (supports hierarchy) |
| `products`              | Product catalog with pricing            |
| `inventory`             | Stock levels per warehouse              |
| `warehouses`            | Warehouse locations                     |
| `orders`                | Order headers with status               |
| `order_items`           | Line items for orders                   |
| `reviews`               | Product reviews and ratings             |
| `promotions`            | Discount codes and offers               |
| `customer_segments`     | Customer grouping for marketing         |
| `customer_activity_log` | Activity tracking                       |

See `src/schema.ts` for complete table definitions.

## Writing Queries

All queries use the `sqlite` package with async/await:

```typescript
import { Database } from "sqlite";

// Single record
export async function getCustomerByEmail(
  db: Database,
  email: string,
): Promise<any> {
  const query = `SELECT * FROM customers WHERE email = ?`;
  return await db.get(query, [email]);
}

// Multiple records
export async function fetchActiveCustomers(db: Database): Promise<any[]> {
  const query = `SELECT * FROM customers WHERE status = 'active'`;
  return await db.all(query);
}
```

**Important:** Always use parameterized queries (`?` placeholders) to prevent SQL injection.

## Query Modules

| Module              | Functions                                       |
| ------------------- | ----------------------------------------------- |
| `customer_queries`  | Customer lookup, search, profiles, segmentation |
| `order_queries`     | Order retrieval, status, history                |
| `product_queries`   | Product catalog, search, categories             |
| `inventory_queries` | Stock levels, warehouse management              |
| `review_queries`    | Product reviews and ratings                     |
| `promotion_queries` | Discount codes, active promotions               |
| `shipping_queries`  | Shipping addresses, delivery                    |
| `analytics_queries` | Sales reports, customer analytics               |

## Claude Code Hooks

This project includes hooks that run automatically during development:

### TypeScript Type Checking (`tsc.js`)

Runs after editing `.ts/.tsx` files. Blocks commits if type errors exist.

### Read Hook (`read_hook.js`)

Prevents reading `.env` files to protect secrets.

### Query Duplication Detection (`query_hook.js`)

Reviews changes to `src/queries/` to prevent duplicate query functions.

## Development Guidelines

1. **All database queries must be in `./src/queries/`**
2. Use parameterized queries for all user input
3. Check existing functions before adding new ones
4. Run TypeScript checks before committing

## License

ISC
