```sql
-- USERS
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    full_name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TEXT NOT NULL
);

-- CATEGORIES (Main Category)
CREATE TABLE categories (
    id TEXT PRIMARY KEY,
    owner_type TEXT NOT NULL CHECK (owner_type IN ('system', 'user')),
    owner_id TEXT, -- nullable if system-owned
    name TEXT NOT NULL,
    icon TEXT,
    created_at TEXT NOT NULL
);

-- SUBCATEGORIES (optional classification under a category)
CREATE TABLE subcategories (
    id TEXT PRIMARY KEY,
    category_id TEXT NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    icon TEXT,
    created_at TEXT NOT NULL
);

-- PRODUCTS (with optional subcategory and category)
CREATE TABLE products (
    id TEXT PRIMARY KEY,
    owner_type TEXT NOT NULL CHECK (owner_type IN ('system', 'user')),
    owner_id TEXT, -- nullable if system-owned
    category_id TEXT REFERENCES categories(id),
    subcategory_id TEXT REFERENCES subcategories(id),
    name TEXT NOT NULL,
    description TEXT,
    created_at TEXT NOT NULL
);

-- REFERENTIAL PRICES for a product (can have multiple per product)
CREATE TABLE product_prices (
    id TEXT PRIMARY KEY,
    product_id TEXT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    price REAL NOT NULL,
    currency TEXT NOT NULL, -- e.g., 'USD', 'BOB'
    location TEXT, -- optional (e.g., 'Bolivia, La Paz')
    source TEXT, -- optional (e.g., 'INDEC', 'local market')
    collected_at TEXT NOT NULL
);

-- TRANSACTIONS (user tracks usage/purchase of product)
CREATE TABLE transactions (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    product_id TEXT NOT NULL REFERENCES products(id),
    quantity REAL NOT NULL,
    total_amount REAL, -- optional: user input or calculated
    created_at TEXT NOT NULL
);
```