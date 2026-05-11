# Payload Trim Baseline Comparison

## Phase 1 — Before (broken endpoint)
Endpoint: GET /api/orders
Raw size: 2,580,409 bytes (~2.46 MB)
Response time: 5.806s
Fields returned per order: ~25 (id, createdAt, updatedAt, status, total, userId, user.id, user.email, user.name, user.address, user.avatarUrl, user.bio, user.role, items[].id, items[].quantity, items[].price, items[].orderId, items[].productId, items[].product.id, items[].product.name, items[].product.description, items[].product.price, items[].product.stock, items[].product.image, items[].product.categoryId, _metadata.processedAt)
Content-Encoding: (none)

## Phase 2 — After Prisma select (no gzip yet)
Endpoint: GET /api/orders (limit=1000)
Raw size: 395,451 bytes (~386 KB)
Fields returned per order: 10 (id, status, total, createdAt, user.id, user.name, user.email, user.avatarUrl, items[].product.name)
Size reduction from Phase 1: ~84.6%
Content-Encoding: (none)

## Phase 3 — After Prisma select + gzip compression
Endpoint: GET /api/orders (with Accept-Encoding: gzip, limit=1000)
Compressed size: 33,714 bytes (~33 KB)
Response time: 0.189s
Content-Encoding: gzip
Size reduction from Phase 1: ~98.7%
Size reduction from Phase 2: ~91.4%

## Summary
Total payload reduction (Phase 1 → Phase 3): 98.7%
Sensitive fields eliminated: user.address, user.bio, user.role, product.description, product.stock, product.categoryId, product.id
Frontend behaviour change: none (component updated to handle pagination wrapper, rendering logic preserved)
Why Gzip Is a Force Multiplier on JSON:
The compressed payload is 91% smaller than the already trimmed payload. This is because field names like "id", "total", "status", "name", and "product" repeat hundreds of times in the JSON array, allowing gzip to collapse these patterns aggressively.
