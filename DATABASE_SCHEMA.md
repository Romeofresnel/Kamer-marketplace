# Schéma de base de données — Marketplace E-commerce (Node.js + Express + MongoDB)

Ce document décrit **toutes les collections** nécessaires pour mettre sur pied une API e-commerce robuste de type **marketplace**, où coexistent deux types d’utilisateurs :

- **Clients** (acheteurs)
- **Vendeurs** (marchands qui gèrent une boutique et vendent des produits)
- (+ rôle **Admin** pour la plateforme)

> Convention : toutes les collections contiennent automatiquement `_id`, `createdAt`, `updatedAt` (via `timestamps: true` de Mongoose). Les références entre collections sont représentées par `ObjectId` + `ref`.

---

## 1. Vue d’ensemble des collections

| # | Collection | Rôle |
|---|---|---|
| 1 | `users` | Compte unique (auth, rôle, profil commun) |
| 2 | `clients` | Profil spécifique des acheteurs |
| 3 | `sellers` | Profil spécifique des vendeurs |
| 4 | `shops` | Boutique d’un vendeur (vitrine) |
| 5 | `addresses` | Adresses de livraison / facturation |
| 6 | `categories` | Catégories de produits (arbre) |
| 7 | `brands` | Marques |
| 8 | `products` | Produits mis en vente |
| 9 | `productVariants` | Déclinaisons (taille, couleur, SKU…) |
| 10 | `inventories` | Stock par variante / entrepôt |
| 11 | `stockMovements` | Historique des mouvements de stock |
| 12 | `reviews` | Avis / notes produits |
| 13 | `questions` | Questions/Réponses sur produits |
| 14 | `carts` | Paniers clients |
| 15 | `wishlists` | Listes de souhaits |
| 16 | `orders` | Commandes |
| 17 | `orderItems` | Lignes de commande (si non embarquées) |
| 18 | `payments` | Paiements |
| 19 | `refunds` | Remboursements |
| 20 | `shipments` | Expéditions / livraisons |
| 21 | `shippingMethods` | Méthodes et tarifs de livraison |
| 22 | `returns` | Retours produits |
| 23 | `disputes` | Litiges client / vendeur |
| 24 | `coupons` | Codes promo |
| 25 | `promotions` | Campagnes / réductions |
| 26 | `payouts` | Reversements aux vendeurs |
| 27 | `transactions` | Mouvements financiers (ledger) |
| 28 | `wallets` | Portefeuille vendeur/client |
| 29 | `notifications` | Notifications in-app / email / push |
| 30 | `messages` | Messagerie client ↔ vendeur |
| 31 | `conversations` | Fil de discussion |
| 32 | `supportTickets` | Service client (SAV) |
| 33 | `banners` | Bannières / mises en avant |
| 34 | `roles` / `permissions` | RBAC (si admin avancé) |
| 35 | `sessions` | Sessions / refresh tokens |
| 36 | `tokens` | Vérif email, reset password, 2FA |
| 37 | `auditLogs` | Journal d’audit |
| 38 | `settings` | Paramètres globaux plateforme |
| 39 | `taxes` | Règles de TVA / taxes |
| 40 | `files` | Uploads / médias |

---

## 2. Détail des collections

### 2.1 `users`
Compte d’authentification commun. Le champ `role` distingue client / vendeur / admin.

```js
{
  _id,
  email: { type: String, unique: true, required: true, lowercase: true },
  phone: { type: String, unique: true, sparse: true },
  passwordHash: String,
  firstName: String,
  lastName: String,
  avatar: String,              // URL
  role: { type: String, enum: ['client', 'seller', 'admin'], required: true },
  status: { type: String, enum: ['pending', 'active', 'suspended', 'banned'], default: 'pending' },
  emailVerifiedAt: Date,
  phoneVerifiedAt: Date,
  twoFactorEnabled: { type: Boolean, default: false },
  lastLoginAt: Date,
  locale: { type: String, default: 'fr' },
  timezone: String,
  deletedAt: Date              // soft delete
}
```
**Indexes** : `email` unique, `phone` unique sparse, `role`.

---

### 2.2 `clients`
Extension du user pour les acheteurs.
```js
{
  userId: { type: ObjectId, ref: 'User', unique: true, required: true },
  defaultAddressId: { type: ObjectId, ref: 'Address' },
  loyaltyPoints: { type: Number, default: 0 },
  birthDate: Date,
  gender: { type: String, enum: ['male', 'female', 'other'] }
}
```

---

### 2.3 `sellers`
Extension du user pour les vendeurs.
```js
{
  userId: { type: ObjectId, ref: 'User', unique: true, required: true },
  companyName: String,
  taxId: String,                 // NIU / SIRET / Registre commerce
  idDocumentUrl: String,         // KYC
  kycStatus: { type: String, enum: ['pending', 'approved', 'rejected'], default: 'pending' },
  kycReviewedAt: Date,
  rating: { type: Number, default: 0 },
  totalSales: { type: Number, default: 0 },
  commissionRate: { type: Number, default: 0.10 },  // 10% par défaut
  bankAccount: {
    holder: String,
    iban: String,
    bic: String,
    mobileMoneyProvider: String, // MTN MoMo, Orange Money...
    mobileMoneyNumber: String
  }
}
```

---

### 2.4 `shops`
Une boutique par vendeur (ou plusieurs selon règles business).
```js
{
  sellerId: { type: ObjectId, ref: 'Seller', required: true },
  name: { type: String, required: true },
  slug: { type: String, unique: true },
  description: String,
  logo: String,
  banner: String,
  categories: [{ type: ObjectId, ref: 'Category' }],
  addressId: { type: ObjectId, ref: 'Address' },
  contactEmail: String,
  contactPhone: String,
  socialLinks: { facebook: String, instagram: String, whatsapp: String },
  rating: { type: Number, default: 0 },
  reviewsCount: { type: Number, default: 0 },
  isActive: { type: Boolean, default: true },
  openingHours: [{ day: String, open: String, close: String }]
}
```
**Indexes** : `slug` unique, `sellerId`.

---

### 2.5 `addresses`
```js
{
  userId: { type: ObjectId, ref: 'User', required: true },
  label: String,                // "Domicile", "Bureau"
  fullName: String,
  phone: String,
  country: String,
  region: String,
  city: String,
  street: String,
  postalCode: String,
  location: {                   // GeoJSON
    type: { type: String, enum: ['Point'], default: 'Point' },
    coordinates: [Number]       // [lng, lat]
  },
  isDefault: { type: Boolean, default: false },
  type: { type: String, enum: ['shipping', 'billing', 'both'], default: 'both' }
}
```
**Indexes** : `userId`, `location` 2dsphere.

---

### 2.6 `categories`
Arbre de catégories (parent/enfant).
```js
{
  name: { type: String, required: true },
  slug: { type: String, unique: true },
  parentId: { type: ObjectId, ref: 'Category', default: null },
  ancestors: [{ _id: ObjectId, name: String, slug: String }],
  image: String,
  icon: String,
  order: Number,
  isActive: { type: Boolean, default: true }
}
```

---

### 2.7 `brands`
```js
{
  name: { type: String, required: true, unique: true },
  slug: String,
  logo: String,
  description: String
}
```

---

### 2.8 `products`
```js
{
  shopId: { type: ObjectId, ref: 'Shop', required: true },
  sellerId: { type: ObjectId, ref: 'Seller', required: true },
  title: { type: String, required: true },
  slug: { type: String, unique: true },
  description: String,
  shortDescription: String,
  categoryId: { type: ObjectId, ref: 'Category', required: true },
  brandId: { type: ObjectId, ref: 'Brand' },
  tags: [String],
  images: [String],
  basePrice: { type: Number, required: true },
  compareAtPrice: Number,       // prix barré
  currency: { type: String, default: 'XAF' },
  hasVariants: { type: Boolean, default: false },
  attributes: [{ name: String, value: String }], // matière, poids...
  sku: { type: String, unique: true, sparse: true },
  stock: { type: Number, default: 0 },           // si pas de variantes
  weightGrams: Number,
  dimensions: { length: Number, width: Number, height: Number },
  status: { type: String, enum: ['draft', 'pending', 'published', 'archived'], default: 'draft' },
  isFeatured: Boolean,
  rating: { type: Number, default: 0 },
  reviewsCount: { type: Number, default: 0 },
  salesCount: { type: Number, default: 0 },
  viewsCount: { type: Number, default: 0 },
  publishedAt: Date
}
```
**Indexes** : `slug` unique, `shopId`, `categoryId`, `sellerId`, text index sur `title`+`description`+`tags`.

---

### 2.9 `productVariants`
```js
{
  productId: { type: ObjectId, ref: 'Product', required: true },
  sku: { type: String, unique: true },
  options: [{ name: String, value: String }], // ex: [{name:'color', value:'rouge'}]
  price: Number,
  compareAtPrice: Number,
  stock: Number,
  images: [String],
  barcode: String,
  isActive: { type: Boolean, default: true }
}
```

---

### 2.10 `inventories`
Stock par variante et par entrepôt (si multi-entrepôts).
```js
{
  productId: { type: ObjectId, ref: 'Product' },
  variantId: { type: ObjectId, ref: 'ProductVariant' },
  warehouseId: ObjectId,        // optionnel
  quantity: Number,
  reserved: Number,             // réservé par paniers/commandes
  safetyStock: Number
}
```

---

### 2.11 `stockMovements`
```js
{
  productId: ObjectId,
  variantId: ObjectId,
  type: { type: String, enum: ['in', 'out', 'adjust', 'return', 'reserve', 'release'] },
  quantity: Number,
  reason: String,
  orderId: { type: ObjectId, ref: 'Order' },
  createdBy: { type: ObjectId, ref: 'User' }
}
```

---

### 2.12 `reviews`
```js
{
  productId: { type: ObjectId, ref: 'Product', required: true },
  orderId: { type: ObjectId, ref: 'Order' },   // review vérifiée
  userId: { type: ObjectId, ref: 'User', required: true },
  rating: { type: Number, min: 1, max: 5, required: true },
  title: String,
  comment: String,
  images: [String],
  sellerReply: { message: String, repliedAt: Date },
  status: { type: String, enum: ['pending', 'approved', 'rejected'], default: 'pending' },
  helpfulCount: Number
}
```
**Index** composite : `productId + userId` unique.

---

### 2.13 `questions`
Q/R publiques sur un produit.
```js
{
  productId: ObjectId,
  userId: ObjectId,
  question: String,
  answers: [{
    sellerId: ObjectId,
    userId: ObjectId,
    message: String,
    createdAt: Date
  }],
  isPublic: { type: Boolean, default: true }
}
```

---

### 2.14 `carts`
```js
{
  userId: { type: ObjectId, ref: 'User' },        // null si anonyme
  sessionId: String,                              // pour invités
  items: [{
    productId: ObjectId,
    variantId: ObjectId,
    shopId: ObjectId,
    quantity: Number,
    priceSnapshot: Number
  }],
  couponCode: String,
  subtotal: Number,
  total: Number,
  currency: String,
  expiresAt: Date
}
```

---

### 2.15 `wishlists`
```js
{
  userId: ObjectId,
  name: { type: String, default: 'Ma liste' },
  products: [{ productId: ObjectId, addedAt: Date }],
  isPublic: Boolean
}
```

---

### 2.16 `orders`
Commande globale (peut contenir plusieurs vendeurs → sub-orders).
```js
{
  orderNumber: { type: String, unique: true },   // ex: KM-2026-000123
  clientId: { type: ObjectId, ref: 'Client', required: true },
  items: [{
    productId: ObjectId,
    variantId: ObjectId,
    sellerId: ObjectId,
    shopId: ObjectId,
    title: String,
    image: String,
    unitPrice: Number,
    quantity: Number,
    subtotal: Number,
    status: { type: String, enum: [
      'pending', 'confirmed', 'preparing', 'shipped',
      'delivered', 'cancelled', 'returned'
    ]}
  }],
  shippingAddress: { /* snapshot address */ },
  billingAddress: { /* snapshot */ },
  shippingMethod: String,
  shippingFee: Number,
  tax: Number,
  discount: Number,
  couponCode: String,
  subtotal: Number,
  total: Number,
  currency: String,
  paymentStatus: { type: String, enum: ['unpaid', 'paid', 'partially_refunded', 'refunded', 'failed'] },
  orderStatus: { type: String, enum: [
    'pending', 'confirmed', 'processing', 'shipped',
    'delivered', 'cancelled', 'returned'
  ], default: 'pending' },
  placedAt: Date,
  deliveredAt: Date,
  cancelledAt: Date,
  cancellationReason: String,
  notes: String
}
```
**Indexes** : `orderNumber` unique, `clientId`, `items.sellerId`, `placedAt`.

> Si tu préfères, extrais `orderItems` dans une **collection séparée** pour faciliter les requêtes côté vendeur.

---

### 2.17 `orderItems` (optionnel, si non embarqué)
```js
{
  orderId: ObjectId,
  productId: ObjectId,
  variantId: ObjectId,
  sellerId: ObjectId,
  shopId: ObjectId,
  quantity: Number,
  unitPrice: Number,
  subtotal: Number,
  status: String,
  trackingNumber: String
}
```

---

### 2.18 `payments`
```js
{
  orderId: { type: ObjectId, ref: 'Order', required: true },
  clientId: ObjectId,
  amount: Number,
  currency: String,
  provider: { type: String, enum: ['stripe', 'paypal', 'mtn_momo', 'orange_money', 'cash_on_delivery', 'bank_transfer'] },
  providerPaymentId: String,
  providerResponse: Object,
  status: { type: String, enum: ['pending', 'succeeded', 'failed', 'refunded', 'cancelled'] },
  paidAt: Date,
  failureReason: String
}
```

---

### 2.19 `refunds`
```js
{
  orderId: ObjectId,
  paymentId: ObjectId,
  amount: Number,
  reason: String,
  status: { type: String, enum: ['requested', 'approved', 'processing', 'completed', 'rejected'] },
  initiatedBy: ObjectId,
  processedAt: Date
}
```

---

### 2.20 `shipments`
```js
{
  orderId: ObjectId,
  sellerId: ObjectId,
  items: [{ orderItemId: ObjectId, quantity: Number }],
  carrier: String,              // DHL, La Poste, coursier local
  trackingNumber: String,
  trackingUrl: String,
  status: { type: String, enum: ['pending', 'in_transit', 'delivered', 'failed', 'returned'] },
  shippedAt: Date,
  estimatedDelivery: Date,
  deliveredAt: Date
}
```

---

### 2.21 `shippingMethods`
```js
{
  name: String,                // "Livraison standard Douala"
  carrier: String,
  regions: [String],
  minDays: Number,
  maxDays: Number,
  baseFee: Number,
  perKgFee: Number,
  freeAbove: Number,           // gratuit si panier > X
  isActive: Boolean
}
```

---

### 2.22 `returns`
```js
{
  orderId: ObjectId,
  orderItemId: ObjectId,
  clientId: ObjectId,
  sellerId: ObjectId,
  reason: String,
  description: String,
  images: [String],
  status: { type: String, enum: ['requested', 'approved', 'rejected', 'received', 'refunded'] },
  resolvedAt: Date
}
```

---

### 2.23 `disputes`
```js
{
  orderId: ObjectId,
  openedBy: { type: String, enum: ['client', 'seller'] },
  clientId: ObjectId,
  sellerId: ObjectId,
  subject: String,
  description: String,
  evidences: [String],
  status: { type: String, enum: ['open', 'under_review', 'resolved', 'closed'] },
  resolution: String,
  assignedTo: ObjectId          // admin
}
```

---

### 2.24 `coupons`
```js
{
  code: { type: String, unique: true },
  description: String,
  type: { type: String, enum: ['percentage', 'fixed', 'free_shipping'] },
  value: Number,
  minOrderAmount: Number,
  maxDiscount: Number,
  usageLimit: Number,
  usageLimitPerUser: Number,
  usedCount: { type: Number, default: 0 },
  appliesTo: { type: String, enum: ['all', 'category', 'product', 'shop'] },
  targetIds: [ObjectId],
  startsAt: Date,
  endsAt: Date,
  isActive: Boolean,
  createdBy: ObjectId
}
```

---

### 2.25 `promotions`
Campagnes marketing globales ou par boutique.
```js
{
  title: String,
  description: String,
  banner: String,
  discountType: { type: String, enum: ['percentage', 'fixed'] },
  discountValue: Number,
  productIds: [ObjectId],
  shopId: ObjectId,
  startsAt: Date,
  endsAt: Date,
  isActive: Boolean
}
```

---

### 2.26 `payouts`
Reversement des ventes au vendeur.
```js
{
  sellerId: ObjectId,
  amount: Number,
  currency: String,
  method: { type: String, enum: ['bank_transfer', 'mobile_money'] },
  status: { type: String, enum: ['pending', 'processing', 'paid', 'failed'] },
  periodStart: Date,
  periodEnd: Date,
  orderIds: [ObjectId],
  transactionRef: String,
  processedAt: Date
}
```

---

### 2.27 `transactions`
Ledger financier (double entrée simplifiée).
```js
{
  userId: ObjectId,
  walletId: ObjectId,
  type: { type: String, enum: ['sale', 'refund', 'commission', 'payout', 'adjustment'] },
  direction: { type: String, enum: ['credit', 'debit'] },
  amount: Number,
  currency: String,
  balanceAfter: Number,
  reference: String,
  relatedOrderId: ObjectId,
  relatedPaymentId: ObjectId,
  note: String
}
```

---

### 2.28 `wallets`
```js
{
  userId: ObjectId,
  balance: { type: Number, default: 0 },
  pendingBalance: { type: Number, default: 0 },  // fonds en attente de validation
  currency: String
}
```

---

### 2.29 `notifications`
```js
{
  userId: ObjectId,
  type: { type: String, enum: ['order', 'payment', 'message', 'promo', 'system'] },
  title: String,
  body: String,
  data: Object,                 // payload (orderId, etc.)
  channel: { type: String, enum: ['in_app', 'email', 'sms', 'push'] },
  readAt: Date,
  sentAt: Date
}
```

---

### 2.30 `messages` & 2.31 `conversations`
Messagerie client ↔ vendeur.
```js
// conversations
{
  participants: [{ userId: ObjectId, role: String }],
  productId: ObjectId,          // optionnel
  orderId: ObjectId,            // optionnel
  lastMessage: String,
  lastMessageAt: Date,
  unread: { clientCount: Number, sellerCount: Number }
}

// messages
{
  conversationId: ObjectId,
  senderId: ObjectId,
  content: String,
  attachments: [String],
  readAt: Date
}
```

---

### 2.32 `supportTickets`
```js
{
  userId: ObjectId,
  subject: String,
  description: String,
  category: { type: String, enum: ['order', 'payment', 'account', 'other'] },
  priority: { type: String, enum: ['low', 'medium', 'high'] },
  status: { type: String, enum: ['open', 'in_progress', 'resolved', 'closed'] },
  assignedTo: ObjectId,
  messages: [{ userId: ObjectId, message: String, attachments: [String], createdAt: Date }]
}
```

---

### 2.33 `banners`
Bannières pour la home / homepage vendeur.
```js
{
  title: String,
  image: String,
  link: String,
  position: { type: String, enum: ['home_top', 'home_middle', 'category', 'shop'] },
  targetId: ObjectId,
  startsAt: Date,
  endsAt: Date,
  isActive: Boolean
}
```

---

### 2.34 `roles` & `permissions` (RBAC avancé, optionnel)
```js
// roles
{ name: String, permissions: [String] }

// permissions
{ code: String, description: String }
```

---

### 2.35 `sessions`
```js
{
  userId: ObjectId,
  refreshTokenHash: String,
  userAgent: String,
  ip: String,
  expiresAt: Date,
  revokedAt: Date
}
```

---

### 2.36 `tokens`
Email verification / reset password / OTP / 2FA.
```js
{
  userId: ObjectId,
  type: { type: String, enum: ['email_verification', 'password_reset', 'otp', '2fa'] },
  tokenHash: String,
  expiresAt: Date,
  usedAt: Date
}
```

---

### 2.37 `auditLogs`
```js
{
  userId: ObjectId,
  action: String,               // 'product.update', 'order.cancel'...
  resource: String,
  resourceId: ObjectId,
  before: Object,
  after: Object,
  ip: String,
  userAgent: String
}
```

---

### 2.38 `settings`
Paramètres globaux (clé/valeur).
```js
{
  key: { type: String, unique: true },
  value: Mixed,
  group: String                 // 'payment', 'shipping', 'general'...
}
```

---

### 2.39 `taxes`
```js
{
  name: String,                 // "TVA 19.25%"
  rate: Number,
  country: String,
  region: String,
  appliesTo: { type: String, enum: ['all', 'category', 'product'] },
  isActive: Boolean
}
```

---

### 2.40 `files`
Table centrale des uploads (images, PDF factures…).
```js
{
  ownerId: ObjectId,
  ownerType: String,            // 'product', 'user', 'shop'...
  filename: String,
  url: String,
  mimeType: String,
  size: Number,
  provider: { type: String, enum: ['local', 's3', 'cloudinary'] }
}
```

---

## 3. Relations principales (résumé)

```
User (1) ──(1)── Client
User (1) ──(1)── Seller ──(1..n)── Shop ──(1..n)── Product ──(1..n)── ProductVariant
Client (1) ──(1..n)── Order ──(1..n)── OrderItem ──(n..1)── Product
Client (1) ──(1..n)── Cart / Wishlist / Address / Review
Order (1) ──(1..n)── Payment / Shipment / Refund / Return
Seller (1) ──(1..n)── Payout / Transaction
User (1) ──(1..n)── Notification / Message / SupportTicket
```

---

## 4. Index recommandés (performance)

- `users.email` (unique), `users.phone` (unique sparse)
- `products`: text index (`title`, `description`, `tags`), `categoryId`, `shopId`, `status`
- `orders`: `clientId`, `items.sellerId`, `orderStatus`, `placedAt`
- `reviews`: `productId + userId` unique
- `addresses.location` : `2dsphere` (géolocalisation livraison)
- `carts.expiresAt` : TTL index
- `sessions.expiresAt` : TTL index
- `tokens.expiresAt` : TTL index
- `notifications.userId + readAt`

---

## 5. Bonnes pratiques pour une API robuste

1. **Auth JWT** (access + refresh tokens) + rôles (`client`, `seller`, `admin`).
2. **Validation** avec `Joi` ou `Zod` sur chaque endpoint.
3. **Pagination** systématique (`?page=&limit=` + curseur pour listings lourds).
4. **Soft delete** (`deletedAt`) plutôt que suppression dure.
5. **Snapshots** : en commande, copier prix/titre/adresse pour rester cohérent même si le produit change.
6. **Transactions MongoDB** (replica set) pour créer `Order + Payment + StockMovement` atomiquement.
7. **Idempotence** : clé unique sur création de paiement / commande (`Idempotency-Key`).
8. **Rate limiting** (`express-rate-limit`) + Helmet + CORS strict.
9. **Logs structurés** (pino/winston) + auditLogs pour traçabilité.
10. **Uploads** via `multer` → S3 / Cloudinary (ne jamais stocker localement en prod).
11. **Webhooks** pour paiements (Stripe, MoMo…) avec signature vérifiée.
12. **Tests** : unitaires (Jest) + intégration (Supertest).
13. **Doc API** : Swagger / OpenAPI.
14. **Env vars** via `dotenv`, secrets hors du repo.

---

## 6. Structure de dossiers suggérée pour l’API

```
src/
  config/              # db, env, logger
  models/              # schemas Mongoose (1 fichier par collection)
  controllers/
  services/            # logique métier
  routes/
  middlewares/         # auth, rbac, validate, errorHandler
  validators/          # Joi/Zod schemas
  utils/
  jobs/                # cron / queues (BullMQ)
  webhooks/
  app.js
  server.js
```

---

Avec ce schéma, tu couvres **authentification multi-rôles**, **gestion catalogue**, **commandes & paiements**, **logistique**, **relation client/vendeur**, **marketing (coupons, promos, bannières)**, **finances (wallet, payouts, ledger)** et **opérations admin (audit, support, disputes)** — soit tout ce qu’il faut pour une marketplace e-commerce sérieuse.
