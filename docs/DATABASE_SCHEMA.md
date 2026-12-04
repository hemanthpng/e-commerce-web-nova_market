# NovaMart Backend Database Schema & ER Documentation

NovaMart uses **MongoDB Atlas** (via the official `mongodb` Node.js driver in [`api/db.js`](../api/db.js)) as its persistent cloud database for Vercel serverless deployments, with automatic local JSON fallback (`data/store.json`) when `MONGODB_URI` is not configured locally.

---

## 1. Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    USERS ||--o| CARTS : "owns active cart"
    USERS ||--o{ ORDERS : "places"
    USERS ||--o{ PAYMENTS : "makes"
    USERS ||--o{ REVIEWS : "writes"
    CATEGORIES ||--o{ PRODUCTS : "contains"
    PRODUCTS ||--o{ REVIEWS : "receives"
    ORDERS ||--|| PAYMENTS : "settled by"
    PRODUCTS ||--o{ CARTS : "added to (productId + quantity)"
    PRODUCTS ||--o{ ORDERS : "ordered in (productId + quantity)"

    USERS {
        string id PK "e.g. usr_john"
        string name
        string email UK "Unique lowercase email"
        string passwordHash "Salted PBKDF2-SHA512 hash"
        string salt "16-byte random hex salt"
        string role "customer | admin"
        string status "approved | pending_approval | rejected"
        string phone
        object address "street, city, state, zip"
        string verificationToken
        datetime verifiedAt
        datetime createdAt
    }

    CATEGORIES {
        string id PK "e.g. cat_electronics"
        string name
        string slug
        string description
        string icon
    }

    PRODUCTS {
        string id PK "e.g. prod_1"
        string name
        string categoryId FK
        string categoryName
        number price "INR price"
        number stock "Available item quantity"
        number rating
        number reviewCount
        boolean featured
        string image
        string description
        array specs
    }

    CARTS {
        string userId PK_FK "References USERS.id"
        array items "productId, name, price, image, quantity, stock"
        datetime updatedAt
    }

    ORDERS {
        string id PK "e.g. ORD-9821"
        string customerId FK
        string customerName
        string customerEmail
        array items "productId, name, price, quantity"
        number subtotal
        string coupon
        number discount
        number shippingFee
        number tax
        number totalAmount
        object shippingAddress
        string paymentMethod
        string paymentStatus "completed | refunded"
        string paymentId FK
        string orderStatus "confirmed | processing | shipped | out_for_delivery | delivered | cancelled | return_in_progress"
        string trackingNumber
        array trackingHistory
        datetime createdAt
        datetime updatedAt
    }

    PAYMENTS {
        string id PK "e.g. PAY-882194"
        string orderId FK
        string customerId FK
        string customerName
        number amount
        number discount
        string coupon
        string paymentMethod
        string gatewayRef
        string status "success | refunded"
        datetime createdAt
    }

    REVIEWS {
        string id PK "e.g. rev_1"
        string productId FK
        string customerId FK
        string customerName
        number rating "1 to 5"
        string comment
        boolean verifiedPurchase
        datetime createdAt
    }

    EMAILS {
        string id PK "e.g. eml_1"
        string to
        string subject
        string body
        string type
        string recipientName
        string status
        datetime sentAt
    }

    SETTINGS {
        string key PK "store_settings"
        boolean allowPublicRegistration
        boolean requireAdminApproval
        datetime updatedAt
    }
```

---

## 2. MongoDB Collections & Indexes

### `users` (Customer & Admin Accounts)
- **Indexes:** `{ id: 1 }` (unique), `{ email: 1 }` (unique)
- **Security:** Passwords are never stored in plain text. Each user has a unique 16-byte `salt` and a 64-byte `PBKDF2-SHA512` (`10,000` iterations) `passwordHash` generated in [`api/db.js`](../api/db.js) and verified with timing-safe comparison in [`api/auth.js`](../api/auth.js).

```json
{
  "id": "usr_john",
  "name": "John Doe",
  "email": "john@example.com",
  "passwordHash": "a94a8fe5ccb19ba6...",
  "salt": "4f8c2d91e0b712a3...",
  "role": "customer",
  "status": "approved",
  "phone": "+1 (555) 234-5678",
  "address": { "street": "742 Evergreen Terrace", "city": "Springfield", "state": "IL", "zip": "62704" },
  "verificationToken": null,
  "verifiedAt": "2026-12-03T10:00:00.000Z",
  "rejectionReason": null,
  "createdAt": "2026-12-03T10:00:00.000Z"
}
```

### `products` (Catalog & Item Stock Quantities)
- **Indexes:** `{ id: 1 }` (unique), `{ categoryId: 1 }`
- **Stock Concurrency:** Checkout atomically decrements `stock` using MongoDB `findOneAndUpdate({ id, stock: { $gte: quantity } }, { $inc: { stock: -quantity } })` so two customers cannot buy the last item simultaneously. Order cancellation atomically restores `stock`.

```json
{
  "id": "prod_1",
  "name": "AuraPulse ANC Wireless Headphones",
  "categoryId": "cat_audio",
  "categoryName": "Audio & Sound",
  "price": 2999,
  "stock": 42,
  "rating": 4.9,
  "reviewCount": 18,
  "featured": true,
  "image": "https://picsum.photos/seed/novamart-seed-54/800/800",
  "description": "Studio-grade wireless headphones with hybrid active noise cancellation.",
  "specs": ["40mm Drivers", "Bluetooth 5.3", "35h Battery"]
}
```

### `carts` (Per-Customer Shopping Cart & Item Quantities)
- **Indexes:** `{ userId: 1 }` (unique)
- **API Endpoints:** `GET /api/cart`, `PUT /api/cart`, `DELETE /api/cart`, `POST /api/cart/items`, `PATCH /api/cart/items/:productId`, `DELETE /api/cart/items/:productId`.
- **Lifecycle:** Synced automatically when a customer adds, increments, decrements, or removes items while signed in; guest cart items are merged upon login; cart is cleared automatically in MongoDB when an order is placed.

```json
{
  "userId": "usr_john",
  "items": [
    {
      "productId": "prod_1",
      "name": "AuraPulse ANC Wireless Headphones",
      "price": 2999,
      "image": "https://picsum.photos/seed/novamart-seed-54/800/800",
      "quantity": 2,
      "stock": 42
    }
  ],
  "updatedAt": "2026-12-03T15:00:00.000Z"
}
```

### `orders`, `payments`, `reviews`, `categories`, `emails`, `settings`
- **`orders`**: Unique `id`, indexed by `customerId`. Stores purchased `items` (with `productId` and `quantity`), coupon/discount/tax/total breakdown, shipping address, payment reference, and milestone `trackingHistory`.
- **`payments`**: Unique `id`, stores `orderId`, `customerId`, `amount`, `gatewayRef`, `paymentMethod`, and `status` (`success` / `refunded`).
- **`reviews`**: Unique `id`, indexed by `productId`. Automatically recalculates product `rating` and `reviewCount`.
- **`categories`**: Unique `id`, product categories.
- **`emails`**: Unique `id`, transactional email audit log displayed in the Admin Mailbox Inspector.
- **`settings`**: Singleton document `{ key: "store_settings", allowPublicRegistration, requireAdminApproval }`.

---

## 3. Equivalent Relational SQL Schema (Reference)

If asked how this data model maps to a relational database (3NF), here is the equivalent SQL schema:

```sql
CREATE TABLE users (
  id VARCHAR(32) PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash CHAR(128) NOT NULL,
  salt CHAR(32) NOT NULL,
  role VARCHAR(20) NOT NULL DEFAULT 'customer',
  status VARCHAR(30) NOT NULL DEFAULT 'pending_approval',
  phone VARCHAR(30),
  address_json TEXT,
  verification_token VARCHAR(100),
  verified_at TIMESTAMP NULL,
  created_at TIMESTAMP NOT NULL
);

CREATE TABLE categories (
  id VARCHAR(32) PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  slug VARCHAR(100),
  description TEXT,
  icon VARCHAR(50)
);

CREATE TABLE products (
  id VARCHAR(32) PRIMARY KEY,
  category_id VARCHAR(32) REFERENCES categories(id),
  name VARCHAR(200) NOT NULL,
  price NUMERIC(10, 2) NOT NULL,
  stock INTEGER NOT NULL CHECK (stock >= 0),
  rating NUMERIC(3, 1) DEFAULT 5.0,
  review_count INTEGER DEFAULT 0,
  featured BOOLEAN DEFAULT FALSE,
  image TEXT,
  description TEXT
);

CREATE TABLE cart_items (
  user_id VARCHAR(32) REFERENCES users(id) ON DELETE CASCADE,
  product_id VARCHAR(32) REFERENCES products(id) ON DELETE CASCADE,
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  updated_at TIMESTAMP NOT NULL,
  PRIMARY KEY (user_id, product_id)
);

CREATE TABLE orders (
  id VARCHAR(32) PRIMARY KEY,
  customer_id VARCHAR(32) REFERENCES users(id),
  subtotal NUMERIC(10, 2) NOT NULL,
  discount NUMERIC(10, 2) DEFAULT 0,
  shipping_fee NUMERIC(10, 2) DEFAULT 0,
  tax NUMERIC(10, 2) NOT NULL,
  total_amount NUMERIC(10, 2) NOT NULL,
  payment_status VARCHAR(20) NOT NULL,
  order_status VARCHAR(30) NOT NULL,
  tracking_number VARCHAR(50),
  created_at TIMESTAMP NOT NULL
);

CREATE TABLE order_items (
  order_id VARCHAR(32) REFERENCES orders(id) ON DELETE CASCADE,
  product_id VARCHAR(32) REFERENCES products(id),
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  unit_price NUMERIC(10, 2) NOT NULL,
  PRIMARY KEY (order_id, product_id)
);
```

---

## 4. Connecting MongoDB Atlas to Vercel (Step-by-Step)

1. Create a free cluster at [MongoDB Atlas](https://www.mongodb.com/atlas) (M0 Free Tier).
2. Under **Database Access**, create a database user (e.g. `novamart_user`) with a strong password.
3. Under **Network Access**, click **Add IP Address** and select **Allow Access from Anywhere (`0.0.0.0/0`)** (required because Vercel serverless functions use dynamic IPs).
4. Click **Connect -> Drivers (Node.js)** and copy your connection string:
   ```
   mongodb+srv://novamart_user:<password>@cluster0.xxxxx.mongodb.net/novamart?retryWrites=true&w=majority
   ```
5. In your **Vercel Dashboard -> Project -> Settings -> Environment Variables**, add:
   - `MONGODB_URI` = your Atlas connection string (with `<password>` replaced)
   - `MONGODB_DB_NAME` = `novamart`
   - `JWT_SECRET` = a long random secret string
6. **Redeploy** the project on Vercel.
7. Visit `https://your-app.vercel.app/api/health` — it will return `"mode": "mongodb"` and show live document counts for all collections (auto-seeded on first request!).
