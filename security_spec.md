# Security Specification & Payload-First TDD (`security_spec.md`)

## 1. Data Invariants
1. **Identity Ownership**: Every document in `/lostItems/{itemId}` belongs strictly to the authenticated, email-verified user whose UID matches `ownerId`.
2. **Initial State Integrity**: Newly created documents must always start with `status == '보관중'` and cannot include `returnedAt`.
3. **One-Way Terminal State Lock**: A document can only transition once from `'보관중'` to `'반환 완료'`. Once `'반환 완료'`, no further updates are permitted.
4. **Temporal Integrity**: `createdAt`, `updatedAt`, and `returnedAt` must equal `request.time`; `createdAt` and `ownerId` are immutable after creation.
5. **Bounded Payload Sizes**: All string fields have strict `minLength`/`maxLength` boundaries (`itemName <= 100`, `category <= 50`, `foundLocation <= 120`, `ownerId <= 128`, `itemId <= 128`).

## 2. The "Dirty Dozen" Adversarial Payloads
1. **Unauthenticated Create**: Create `/lostItems/item_1` with `request.auth == null` -> `PERMISSION_DENIED`.
2. **Unverified Email Create**: Create with `request.auth.token.email_verified == false` -> `PERMISSION_DENIED`.
3. **Identity Spoofing**: Create with `ownerId: "victim_uid"` while authenticated as `"attacker_uid"` -> `PERMISSION_DENIED`.
4. **State Shortcutting on Create**: Create with `status: "반환 완료"` instead of `"보관중"` -> `PERMISSION_DENIED`.
5. **Shadow Field Injection on Create**: Create with extra key `"isAdmin": true` -> `PERMISSION_DENIED`.
6. **Client Timestamp Forgery**: Create with backdated `createdAt` not equal to `request.time` -> `PERMISSION_DENIED`.
7. **ID Poisoning**: Create at `/lostItems/bad$id..1500chars` -> `PERMISSION_DENIED`.
8. **Value Poisoning (Oversized String)**: Create with `itemName` of 500 characters (> 100) -> `PERMISSION_DENIED`.
9. **Unauthorized Update (Cross-User)**: User B attempts to mark User A's item as `'반환 완료'` -> `PERMISSION_DENIED`.
10. **Terminal State Bypass**: Attempt to revert `status` from `'반환 완료'` back to `'보관중'` -> `PERMISSION_DENIED`.
11. **Immortal Field Tampering**: Attempt to change `itemName`, `ownerId`, or `createdAt` during a return update -> `PERMISSION_DENIED`.
12. **Blanket List Query Scraping**: List `/lostItems` without `where('ownerId', '==', uid)` -> `PERMISSION_DENIED`.
