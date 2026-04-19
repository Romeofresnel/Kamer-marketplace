# Kamer-marketplace — Schéma de base de données détaillé

Document de référence technique pour l'API Node.js + Express + MongoDB (Mongoose).

Ce schéma implémente **toutes les règles métier validées** :
- 3 rôles : client, seller, admin
- 3 plans vendeur (Basic 3% / Milieu 2% / Pro 0,1%) + plan expiré à 25%
- Quotas de produits phares (3 / 5 / 8) + placement payant 2 semaines
- Paiement en 2 phases (50% immédiat / 50% après confirmation)
- Confirmation client par QR code, push ou app
- Relance à 48h, auto-confirmation à J+7
- 3 tentatives de reversement max puis annulation
- Remboursement par le vendeur, système de trust score (±5), badge vérifié
- Messagerie privée + groupes de vente (mêmes tables)

---

## Conventions globales

- Tous les documents ont `_id` (ObjectId) auto-généré par MongoDB.
- Tous les schémas activent `timestamps: true` → ajoute `createdAt` et `updatedAt`.
- Les relations sont représentées par `ObjectId` + `ref`.
- Les champs `(snapshot)` sont copiés au moment T et ne changent plus, même si la source change.
- Les champs marqués `(denormalized)` sont recalculés pour performance.
- Soft delete via `deletedAt` quand applicable.

---

## 1. `users`

Authentification commune à tous les rôles + adresses et panier embarqués.

| Champ | Type | Détails |
|---|---|---|
| `email` | String | unique, lowercase, required |
| `phone` | String | unique sparse |
| `passwordHash` | String | bcrypt |
| `firstName` | String | required |
| `lastName` | String | required |
| `avatar` | String | URL |
| `role` | String | enum: `client` \| `seller` \| `admin`, required |
| `status` | String | enum: `pending` \| `active` \| `suspended` \| `banned`, default `pending` |
| `emailVerifiedAt` | Date | |
| `phoneVerifiedAt` | Date | |
| `twoFactorEnabled` | Boolean | default false |
| `lastLoginAt` | Date | |
| `locale` | String | default `fr` |
| `timezone` | String | |
| `preferredCurrency` | String | default `XAF` |
| `addresses` | Array | voir sous-schéma ci-dessous |
| `cart` | Object | voir sous-schéma ci-dessous |
| `notificationPrefs` | Object | `{ inApp: Boolean, push: Boolean, email: Boolean }` |
| `refreshTokenHash` | String | pour JWT refresh |
| `passwordResetToken` | String | |
| `passwordResetExpiresAt` | Date | |
| `emailVerificationToken` | String | |
| `deletedAt` | Date | soft delete |

**Sous-schéma `addresses[]`** :
```
{
  _id, label ("Domicile", "Bureau"),
  fullName, phone,
  country, region, city, street, postalCode,
  location: { type: 'Point', coordinates: [lng, lat] },
  isDefault: Boolean,
  type: enum 'shipping' | 'billing' | 'both'
}
```

**Sous-schéma `cart`** :
```
{
  items: [{
    productId: ObjectId ref Product,
    variantId: ObjectId,          // l'_id de la variante dans products.variants
    shopId: ObjectId ref Shop,
    quantity: Number,
    priceSnapshot: Number,
    currency: String,
    addedAt: Date
  }],
  couponCode: String,
  updatedAt: Date
}
```

**Index** : `email` unique, `phone` unique sparse, `role`, `addresses.location` 2dsphere.

---

## 2. `sellers`

Extension du user pour les vendeurs : abonnement, KYC, QR code, comptes de paiement.

| Champ | Type | Détails |
|---|---|---|
| `userId` | ObjectId ref User | unique, required |
| `companyName` | String | |
| `taxId` | String | NIU / SIRET |
| `idDocumentUrl` | String | URL du document KYC |
| `kycStatus` | String | enum: `pending` \| `approved` \| `rejected`, default `pending` |
| `kycReviewedAt` | Date | |
| `kycReviewedBy` | ObjectId ref User | admin |
| `subscriptionPlan` | String | enum: `basic` \| `mid` \| `pro` \| `expired`, default `basic` |
| `subscriptionStartedAt` | Date | |
| `subscriptionExpiresAt` | Date | à surveiller par cron |
| `subscriptionAutoRenew` | Boolean | default false |
| `lastSubscriptionPaymentId` | ObjectId ref Payment | |
| `confirmationQrToken` | String | UUID unique pour le QR de confirmation |
| `payoutMethod` | String | enum: `bank` \| `orange_money` \| `mtn_money` |
| `payoutDetails` | Object | voir ci-dessous |
| `totalSalesCount` | Number | default 0 |
| `totalRevenue` | Number | default 0 |
| `failedPayoutsCount` | Number | default 0 (compteur pour déclencher un blocage éventuel) |

**Sous-schéma `payoutDetails`** :
```
{
  bank: { holder, iban, bic, bankName },
  orangeMoney: { phone, holder },
  mtnMoney: { phone, holder }
}
```

**Règles de plan (constantes dans le code, pas en base)** :

| Plan | Boutiques max | Phares gratuits | Commission |
|---|---|---|---|
| basic | 1 | 3 | 0.03 |
| mid | 5 | 5 | 0.02 |
| pro | 10 | 8 | 0.001 |
| expired | illimité (mais boutique cachée) | 0 | 0.25 |

**Index** : `userId` unique, `confirmationQrToken` unique, `subscriptionPlan`, `subscriptionExpiresAt` (pour cron d'expiration).

---

## 3. `shops`

La boutique d'un vendeur. Un vendeur peut en avoir 1 / 5 / 10 selon son plan.

| Champ | Type | Détails |
|---|---|---|
| `sellerId` | ObjectId ref Seller | required |
| `name` | String | required |
| `slug` | String | unique, généré à partir du nom |
| `description` | String | |
| `logo` | String | URL |
| `banner` | String | URL |
| `categoryIds` | [ObjectId] ref Category | catégories principales |
| `contact` | Object | `{ email, phone, whatsapp }` |
| `socialLinks` | Object | `{ facebook, instagram, tiktok }` |
| `address` | Object | `{ country, city, street, location: { type: 'Point', coordinates } }` |
| `openingHours` | Array | `[{ day, open, close }]` |
| `followersCount` | Number | (denormalized) default 0 |
| `trustScore` | Number | default 0, plancher 0 |
| `verifiedBadge` | Boolean | default false |
| `badgeSuspendedUntil` | Date | si défini, le badge est suspendu jusqu'à cette date |
| `totalOrdersCount` | Number | (denormalized) |
| `confirmedOrdersCount` | Number | (denormalized) |
| `featuredProductsCount` | Number | (denormalized) produits phares actifs |
| `isVisible` | Boolean | default true, passe à false si abonnement expiré |
| `isActive` | Boolean | default true (désactivation manuelle par admin) |

**Règles de calcul du trust score** :
- +5 : confirmation client reçue, livraison dans les délais, remboursement correct
- −5 : remboursement légitime refusé/ignoré, reversement échoué, commande annulée pour non-livraison
- Badge obtenu à ≥ 50 points
- Badge perdu si descend sous 20 points
- Suspension 7 jours sur refus de remboursement

**Index** : `slug` unique, `sellerId`, `followersCount` desc (top shops), `isVisible + isActive`, `verifiedBadge`, `address.location` 2dsphere.

---

## 4. `shopFollowers`

Qui suit quelle boutique. Table de jointure.

| Champ | Type | Détails |
|---|---|---|
| `shopId` | ObjectId ref Shop | required |
| `userId` | ObjectId ref User | required |
| `followedAt` | Date | default now |
| `notificationsEnabled` | Boolean | default true (nouveaux produits, posts de groupe) |

**Index** : compound `(shopId, userId)` unique, `shopId`, `userId`.

---

## 5. `categories`

Arborescence des catégories.

| Champ | Type | Détails |
|---|---|---|
| `name` | String | required |
| `slug` | String | unique |
| `parentId` | ObjectId ref Category | nullable |
| `ancestors` | Array | `[{ _id, name, slug }]` pour breadcrumb rapide |
| `image` | String | |
| `icon` | String | |
| `order` | Number | ordre d'affichage |
| `isActive` | Boolean | default true |

**Index** : `slug` unique, `parentId`.

---

## 6. `products`

Produits avec **variantes embarquées** (taille / couleur…).

| Champ | Type | Détails |
|---|---|---|
| `shopId` | ObjectId ref Shop | required |
| `sellerId` | ObjectId ref Seller | required (denormalized pour requêtes vendeur) |
| `title` | String | required |
| `slug` | String | unique |
| `description` | String | |
| `shortDescription` | String | |
| `categoryId` | ObjectId ref Category | required |
| `tags` | [String] | |
| `images` | [String] | URLs |
| `basePrice` | Number | required |
| `compareAtPrice` | Number | prix barré |
| `currency` | String | required |
| `hasVariants` | Boolean | default false |
| `variants` | Array | voir ci-dessous |
| `sku` | String | si pas de variantes |
| `stock` | Number | si pas de variantes |
| `attributes` | Array | `[{ name, value }]` (matériau, poids…) |
| `weightGrams` | Number | |
| `dimensions` | Object | `{ length, width, height }` |
| `status` | String | enum: `draft` \| `pending` \| `published` \| `archived` \| `suspended` |
| `isFeatured` | Boolean | produit phare actif |
| `featuredSource` | String | enum: `quota` \| `paid` |
| `featuredStartedAt` | Date | |
| `featuredUntil` | Date | date de fin du boost (pour les paid, +14 jours) |
| `featuredPaymentId` | ObjectId ref Payment | si paid |
| `likesCount` | Number | (denormalized) |
| `commentsCount` | Number | (denormalized) |
| `salesCount` | Number | (denormalized) |
| `viewsCount` | Number | (denormalized) |
| `publishedAt` | Date | |
| `deletedAt` | Date | soft delete |

**Sous-schéma `variants[]`** :
```
{
  _id,                              // auto
  sku: String (unique globalement),
  options: [{ name: 'color', value: 'rouge' }, { name: 'size', value: 'M' }],
  price: Number,
  compareAtPrice: Number,
  stock: Number,
  images: [String],
  isActive: Boolean
}
```

**Index** : `slug` unique, `shopId`, `sellerId`, `categoryId`, `status + isFeatured`, `featuredUntil` (pour cron de désactivation), text index sur `title + description + tags`.

---

## 7. `productLikes`

| Champ | Type | Détails |
|---|---|---|
| `productId` | ObjectId ref Product | required |
| `userId` | ObjectId ref User | required |

**Index** : compound `(productId, userId)` unique, `productId`, `userId`.

---

## 8. `productComments`

Commentaires + réponses.

| Champ | Type | Détails |
|---|---|---|
| `productId` | ObjectId ref Product | required |
| `userId` | ObjectId ref User | required |
| `content` | String | required, max 1000 chars |
| `parentId` | ObjectId ref ProductComment | nullable (pour les réponses) |
| `likesCount` | Number | default 0 |
| `isEdited` | Boolean | default false |
| `isDeleted` | Boolean | default false |

**Index** : `productId + createdAt`, `userId`, `parentId`.

---

## 9. `orders`

Commande client + lignes embarquées (une par produit). C'est **la table la plus riche** car elle porte tout le cycle de vie de la transaction.

| Champ | Type | Détails |
|---|---|---|
| `orderNumber` | String | unique, human-readable (ex: `KM-2026-000123`) |
| `clientId` | ObjectId ref User | required |
| `items` | Array | voir ci-dessous |
| `shippingAddress` | Object | snapshot complet |
| `billingAddress` | Object | snapshot (optionnel) |
| `subtotal` | Number | somme des subtotals items |
| `shippingFee` | Number | |
| `tax` | Number | |
| `discount` | Number | |
| `couponCode` | String | |
| `total` | Number | montant payé par le client |
| `currency` | String | |
| `paymentId` | ObjectId ref Payment | |
| `paymentStatus` | String | enum: `unpaid` \| `paid` \| `partially_refunded` \| `refunded` \| `failed` |
| `orderStatus` | String | enum: `pending` \| `processing` \| `shipped` \| `delivered` \| `completed` \| `cancelled` \| `partially_refunded` \| `refunded` (calculé depuis les items) |
| `placedAt` | Date | |
| `notes` | String | message du client |

**Sous-schéma `items[]` — le cœur du système** :
```
{
  _id,
  productId, variantId, sellerId, shopId,
  
  // snapshot au moment de la commande
  title, image, unitPrice, currency, quantity, subtotal,
  
  // commission calculée au moment de la commande selon le plan du vendeur
  commissionRate,          // ex: 0.03, 0.02, 0.001, 0.25
  commissionAmount,
  sellerNet,               // subtotal - commissionAmount
  initialPayoutAmount,     // sellerNet * 0.5
  finalPayoutAmount,       // sellerNet * 0.5
  
  // cycle de vie
  status,                  // enum: pending | preparing | shipped | delivered | confirmed_by_client | cancelled | returned | refunded
  
  // logistique
  trackingNumber, trackingCarrier,
  shippedAt,
  deliveredAt,             // renseigné quand le vendeur marque comme livré
  confirmationDeadline,    // = deliveredAt + 7 jours
  
  // confirmation
  clientConfirmedAt,
  confirmationMethod,      // enum: qr_scan | push | app | auto
  autoConfirmedAt,
  
  // payouts
  initialPayoutId,         // ref Payout (phase 1 - 50%)
  finalPayoutId,           // ref Payout (phase 2 - 50%, nullable jusqu'à confirmation)
  
  // annulation
  cancelledAt,
  cancelledBy,             // enum: client | seller | system
  cancellationReason,
  
  // remboursement
  refundRequestedAt,
  refundReason,
  refundStatus,            // enum: none | pending | approved | refused | completed
  refundRefusedReason,
  refundAmount,
  refundedAt,
  refundPayoutId           // ref Payout (type refund)
}
```

**Index** : `orderNumber` unique, `clientId + placedAt`, `items.sellerId + items.status`, `items.shopId`, `orderStatus`, `items.confirmationDeadline` (cron auto-confirmation).

---

## 10. `payments`

**Tout l'argent entrant** dans la plateforme (commande client, abonnement vendeur, placement produit phare).

| Champ | Type | Détails |
|---|---|---|
| `type` | String | enum: `order` \| `subscription` \| `featured_placement` |
| `payerId` | ObjectId ref User | |
| `orderId` | ObjectId ref Order | si type=order |
| `sellerId` | ObjectId ref Seller | si type=subscription ou featured |
| `productId` | ObjectId ref Product | si type=featured |
| `subscriptionPlan` | String | si type=subscription |
| `amount` | Number | |
| `currency` | String | |
| `provider` | String | enum: `card_stripe` \| `orange_money` \| `mtn_money` |
| `providerPaymentId` | String | ID fourni par le prestataire |
| `providerResponse` | Object | réponse brute (pour debug) |
| `status` | String | enum: `pending` \| `succeeded` \| `failed` \| `refunded` \| `cancelled` |
| `paidAt` | Date | |
| `failedAt` | Date | |
| `failureReason` | String | |
| `idempotencyKey` | String | unique, pour éviter doubles paiements |
| `metadata` | Object | |

**Index** : `payerId`, `orderId`, `sellerId`, `type + status`, `providerPaymentId`, `idempotencyKey` unique.

---

## 11. `payouts`

**Tout l'argent sortant** de la plateforme vers les vendeurs (ou remboursements vers clients).

| Champ | Type | Détails |
|---|---|---|
| `sellerId` | ObjectId ref Seller | (null si refund vers client) |
| `clientId` | ObjectId ref User | (renseigné si phase=refund) |
| `orderId` | ObjectId ref Order | |
| `orderItemId` | ObjectId | l'_id de la ligne concernée dans `orders.items` |
| `phase` | String | enum: `initial` \| `final` \| `refund` |
| `amount` | Number | |
| `currency` | String | |
| `method` | String | enum: `bank` \| `orange_money` \| `mtn_money` |
| `recipientDetails` | Object | snapshot des coordonnées (au cas où elles changent) |
| `providerTransferId` | String | ID du virement côté prestataire |
| `providerResponse` | Object | |
| `status` | String | enum: `pending` \| `processing` \| `success` \| `failed` \| `cancelled` |
| `attemptCount` | Number | default 0, max 3 |
| `lastAttemptAt` | Date | |
| `nextRetryAt` | Date | quand retenter (backoff exponentiel) |
| `failureReason` | String | |
| `completedAt` | Date | |

**Règle cron** : toutes les X minutes, reprendre les `payouts` où `status=failed && attemptCount<3 && nextRetryAt<=now`. À 3 échecs : `status=cancelled`, marquer la ligne de commande comme annulée, notifier client et vendeur.

**Index** : `sellerId + status`, `orderId`, `orderItemId`, `phase`, `status + nextRetryAt` (retry job).

---

## 12. `notifications`

Toutes les notifs in-app. Le push et l'email sont envoyés en parallèle via des services externes mais on garde toujours la trace ici.

| Champ | Type | Détails |
|---|---|---|
| `userId` | ObjectId ref User | required |
| `type` | String | enum (voir liste ci-dessous) |
| `title` | String | |
| `body` | String | |
| `data` | Object | payload (orderId, shopId, messageId…) |
| `channels` | Object | `{ inApp: true, push: Boolean, email: Boolean }` |
| `inAppReadAt` | Date | |
| `pushSentAt` | Date | |
| `emailSentAt` | Date | |
| `priority` | String | enum: `low` \| `normal` \| `high` |
| `actionUrl` | String | deep link vers l'écran concerné |

**Types d'événements à prévoir** :
- `order_placed`, `order_paid`, `order_shipped`, `order_delivered`
- `confirmation_reminder_48h`, `order_auto_confirmed`
- `new_order_received` (vendeur)
- `payout_sent`, `payout_failed`, `bank_details_issue`
- `order_cancelled_payout_failure`
- `refund_requested` (vendeur), `refund_approved`, `refund_refused`, `refund_completed`
- `badge_obtained`, `badge_suspended`, `trust_score_updated`
- `subscription_expiring_soon` (7 jours avant), `subscription_expired`
- `new_follower`, `new_like`, `new_comment`, `new_reply`
- `new_group_post`, `added_to_group`, `removed_from_group`
- `new_message`
- `featured_product_expiring`, `featured_placement_confirmed`

**Index** : `userId + createdAt` desc, `userId + inAppReadAt` (compter les non lues), `type`.

---

## 13. `conversations`

**Sert à la fois** aux discussions privées client ↔ vendeur **et** aux groupes de vente. Différencié par le champ `type`.

| Champ | Type | Détails |
|---|---|---|
| `type` | String | enum: `direct` \| `group` |
| `name` | String | (pour les groupes) |
| `description` | String | (pour les groupes) |
| `coverImage` | String | (pour les groupes) |
| `shopId` | ObjectId ref Shop | (pour les groupes, propriétaire) |
| `createdBy` | ObjectId ref User | |
| `participantUserIds` | [ObjectId] | (denormalized, surtout utile pour les direct chats) |
| `memberCount` | Number | (denormalized) |
| `productContext` | ObjectId ref Product | si la conv. démarre depuis un produit |
| `orderContext` | ObjectId ref Order | si la conv. est liée à une commande |
| `lastMessage` | Object | `{ content, senderId, sentAt, type }` |
| `lastActivityAt` | Date | pour trier |
| `isArchived` | Boolean | |

**Règle métier** :
- À la **création d'un groupe** (type=`group`), l'API insère automatiquement **un `conversationMembers` pour chaque follower** de la boutique.
- En **direct**, `participantUserIds` contient exactement 2 users.

**Index** : `type + lastActivityAt` desc, `participantUserIds`, `shopId + type`.

---

## 14. `conversationMembers`

Membres d'une conversation — indispensable quand un groupe peut avoir des milliers d'abonnés.

| Champ | Type | Détails |
|---|---|---|
| `conversationId` | ObjectId ref Conversation | required |
| `userId` | ObjectId ref User | required |
| `role` | String | enum: `member` \| `admin` \| `owner` (owner = vendeur créateur) |
| `joinedAt` | Date | default now |
| `leftAt` | Date | renseigné si quitté ou exclu |
| `removedBy` | ObjectId ref User | si exclu par le owner |
| `mutedUntil` | Date | |
| `lastReadMessageId` | ObjectId ref Message | |
| `lastReadAt` | Date | |
| `unreadCount` | Number | (denormalized) |

**Index** : compound `(conversationId, userId)` unique, `userId + leftAt` (lister les conversations actives d'un user), `conversationId + leftAt`.

---

## 15. `messages`

Messages privés ET posts dans les groupes.

| Champ | Type | Détails |
|---|---|---|
| `conversationId` | ObjectId ref Conversation | required |
| `senderId` | ObjectId ref User | required |
| `type` | String | enum: `text` \| `image` \| `product` \| `order` \| `system` |
| `content` | String | |
| `attachments` | Array | `[{ url, mimeType, size, width, height }]` |
| `productRef` | ObjectId ref Product | si le message met en avant un produit |
| `orderRef` | ObjectId ref Order | |
| `replyToMessageId` | ObjectId ref Message | réponse à un autre message |
| `readBy` | Array | `[{ userId, readAt }]` (surtout utile pour les groupes) |
| `reactions` | Array | `[{ userId, emoji, reactedAt }]` |
| `editedAt` | Date | |
| `isDeleted` | Boolean | |
| `deletedAt` | Date | |
| `deletedBy` | ObjectId ref User | |

**Index** : `conversationId + createdAt` desc (charger l'historique), `senderId`.

---

## Flux critiques — comment les données bougent

### Flux 1 : Le client passe une commande (multi-vendeurs)

```
1. POST /orders
   ├─ Création d'1 `orders` avec N items (groupés par vendeur)
   ├─ Calcul de la commission de chaque item selon le plan du vendeur
   ├─ Calcul de initialPayoutAmount (50%) et finalPayoutAmount (50%)
   └─ orders.paymentStatus = 'unpaid', items[*].status = 'pending'

2. POST /payments (Stripe / Orange Money / MTN)
   ├─ Création d'1 `payments` (type=order, status=pending)
   ├─ Redirection/interaction avec le provider
   └─ Webhook du provider -> payments.status = 'succeeded'

3. Trigger automatique après succès du paiement :
   ├─ orders.paymentStatus = 'paid', items[*].status = 'preparing'
   ├─ Pour CHAQUE vendeur distinct :
   │    ├─ Création d'1 `payouts` (phase=initial, status=pending)
   │    ├─ Appel API provider pour virement au vendeur
   │    └─ Au succès : payouts.status = 'success', items[*].initialPayoutId renseigné
   ├─ Notification au client : order_paid
   └─ Notification à CHAQUE vendeur : new_order_received
```

### Flux 2 : Le vendeur livre, le client confirme

```
1. PATCH /orders/:id/items/:itemId/ship (par le vendeur)
   ├─ items[i].status = 'shipped', items[i].shippedAt = now
   └─ Notif client : order_shipped

2. PATCH /orders/:id/items/:itemId/deliver (par le vendeur)
   ├─ items[i].status = 'delivered', items[i].deliveredAt = now
   ├─ items[i].confirmationDeadline = now + 7 jours
   └─ Notif client : order_delivered (avec CTA "Confirmer")

3. POST /orders/confirm (par le client - 3 canaux)
   Canal QR : POST /confirm-qr  body: { qrToken, orderItemId }
     → récupère le seller via confirmationQrToken
     → vérifie que l'item appartient bien au client et au seller
   Canal push : deep link vers l'app avec orderItemId
   Canal app : bouton dans l'écran de commande
   
   Traitement identique dans les 3 cas :
   ├─ items[i].status = 'confirmed_by_client'
   ├─ items[i].clientConfirmedAt = now
   ├─ items[i].confirmationMethod = 'qr_scan' | 'push' | 'app'
   ├─ Création d'1 `payouts` (phase=final, status=pending)
   ├─ Appel API provider pour virement des 50% restants
   ├─ shops.confirmedOrdersCount++, shops.trustScore += 5
   ├─ Recalcul verifiedBadge
   └─ Notif vendeur : trust_score_updated
```

### Flux 3 : Confirmation automatique à J+7

```
Cron quotidien :
  Filtrer orders.items où :
    - status = 'delivered'
    - confirmationDeadline <= now
    - clientConfirmedAt = null
  
  Pour chaque item :
    ├─ items[i].status = 'confirmed_by_client'
    ├─ items[i].autoConfirmedAt = now
    ├─ items[i].confirmationMethod = 'auto'
    ├─ Déclencher le payout final (phase=final)
    ├─ shops.trustScore += 5 (on considère que c'est une livraison réussie)
    └─ Notif client + vendeur : order_auto_confirmed
```

### Flux 4 : Relance à 48h

```
Cron toutes les heures :
  Filtrer orders.items où :
    - status = 'delivered'
    - deliveredAt + 48h <= now
    - clientConfirmedAt = null
    - dernière notif confirmation_reminder_48h > 24h ou inexistante
  
  Pour chaque item :
    └─ Notif client : confirmation_reminder_48h
```

### Flux 5 : Échec de reversement (3 essais)

```
Cron toutes les 30 min :
  Filtrer payouts où :
    - status = 'failed'
    - attemptCount < 3
    - nextRetryAt <= now
  
  Pour chaque payout :
    ├─ Retry via l'API provider
    ├─ attemptCount++, lastAttemptAt = now
    ├─ Succès : status = 'success', completedAt = now
    └─ Échec :
         ├─ nextRetryAt = now + backoff(attemptCount)   // ex: 30min, 2h, 6h
         ├─ failureReason renseigné
         └─ Si attemptCount >= 3 :
              ├─ payouts.status = 'cancelled'
              ├─ orders.items[i].status = 'cancelled'
              ├─ orders.items[i].cancelledBy = 'system'
              ├─ orders.items[i].cancellationReason = 'payout_failed_3_attempts'
              ├─ Rembourser le client (créer payouts phase=refund)
              ├─ sellers.failedPayoutsCount++, shops.trustScore -= 5
              ├─ Notif client : order_cancelled_payout_failure
              └─ Notif vendeur : bank_details_issue
```

### Flux 6 : Demande et traitement de remboursement

```
1. POST /orders/:id/items/:itemId/refund-request (par le client)
   ├─ items[i].refundStatus = 'pending'
   ├─ items[i].refundRequestedAt = now
   ├─ items[i].refundReason = body.reason
   └─ Notif vendeur : refund_requested

2. POST /orders/:id/items/:itemId/refund-approve (par le vendeur)
   ├─ items[i].refundStatus = 'approved'
   ├─ Création d'1 `payouts` (phase=refund, clientId renseigné)
   ├─ Virement vers le client
   ├─ Au succès : items[i].refundStatus = 'completed', refundedAt = now
   ├─ shops.trustScore += 5
   └─ Notif client : refund_completed

   OU
   
   POST /orders/:id/items/:itemId/refund-refuse
   ├─ items[i].refundStatus = 'refused'
   ├─ items[i].refundRefusedReason = body.reason
   └─ (pas de pénalité automatique ici car motif peut être légitime ;
       l'admin tranche en cas de litige)

3. Si le vendeur IGNORE la demande pendant > 48h :
   Cron :
     ├─ shops.trustScore -= 5
     ├─ shops.badgeSuspendedUntil = now + 7 jours
     ├─ shops.verifiedBadge = false
     └─ Notif vendeur : badge_suspended
```

### Flux 7 : Création d'un groupe de vente

```
POST /shops/:shopId/groups
   ├─ Création d'1 `conversations` (type=group, shopId renseigné)
   ├─ Insertion d'1 `conversationMembers` pour le vendeur (role=owner)
   └─ Pour chaque shopFollowers de ce shop :
        ├─ Insertion d'1 `conversationMembers` (role=member)
        └─ Notif : added_to_group
```

### Flux 8 : Abonnement vendeur qui expire

```
Cron quotidien :
  Filtrer sellers où subscriptionExpiresAt <= now :
    ├─ sellers.subscriptionPlan = 'expired'
    ├─ Pour chacune de ses shops : shops.isVisible = false
    ├─ Ses produits ne sortent plus dans les listings publics (filtrés à la requête)
    ├─ La commission appliquée devient 25%
    └─ Notif vendeur : subscription_expired

Cron 7 jours avant :
    └─ Notif vendeur : subscription_expiring_soon
```

---

## Résumé des index critiques à créer dès le début

| Collection | Index | Raison |
|---|---|---|
| users | `email` unique | login |
| users | `addresses.location` 2dsphere | géoloc |
| sellers | `confirmationQrToken` unique | scan QR |
| sellers | `subscriptionExpiresAt` | cron expiration |
| shops | `slug` unique | URLs publiques |
| shops | `followersCount` desc | top shops |
| products | text (`title + description + tags`) | recherche |
| products | `featuredUntil` | cron désactivation |
| orders | `orderNumber` unique | référence client |
| orders | `items.sellerId + items.status` | dashboard vendeur |
| orders | `items.confirmationDeadline` | cron auto-confirm |
| payments | `idempotencyKey` unique | éviter doubles paiements |
| payouts | `status + nextRetryAt` | cron de retry |
| notifications | `userId + inAppReadAt` | badge notifs |
| conversations | `participantUserIds` | lister les convs d'un user |
| conversationMembers | `(conversationId, userId)` unique | éviter doublons |
| messages | `conversationId + createdAt` desc | charger l'historique |

---

## Structure de dossiers recommandée pour l'API

```
src/
  config/              db, env, logger, constants (plans, trust-rules)
  models/              1 fichier par collection (User.js, Seller.js, ...)
  controllers/         handlers HTTP, minces
  services/            logique métier (orderService, payoutService, trustService...)
  middlewares/         auth, rbac, validate, errorHandler, rateLimit
  validators/          schémas Joi / Zod par endpoint
  routes/              définition des routes Express
  jobs/                crons (autoConfirm, payoutRetry, subscriptionExpiry, reminders)
  webhooks/            stripe, orange, mtn
  integrations/        wrappers API (stripe.js, orangeMoney.js, mtnMoney.js)
  utils/               helpers (qr, slug, money, dates)
  app.js
  server.js
```

---

## Checklist de mise en route

1. ✅ Valider ce schéma avec toi
2. Créer le projet Node.js : `npm init -y`, installer Express + Mongoose + Joi + bcrypt + jsonwebtoken + dotenv + helmet + cors + express-rate-limit + pino
3. Mettre en place la config DB + variables d'environnement
4. Créer les 15 modèles Mongoose
5. Implémenter l'auth (register/login/refresh/verify)
6. Implémenter le CRUD des entités publiques (catégories, produits, shops)
7. Implémenter le flux commande + paiement + payouts
8. Implémenter les crons (auto-confirm, retry payouts, subscription)
9. Implémenter la messagerie et les groupes
10. Swagger / OpenAPI
11. Tests (Jest + Supertest)
12. Déploiement

**C'est ton document de référence. On peut passer au code quand tu veux.**
