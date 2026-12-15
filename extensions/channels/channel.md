# DP-1 Channel Extension (v1.1.0)

*A formal extension to DP-1 v1.0.0+ for collaborative, persistent feeds of playlists with enhanced metadata and curation capabilities.*

**Specification version:** 1.1.0  
**Status:** Released Extension  
**DP-1 compatibility:** v1.0.0+  
**Published:** 2026-10-29

---

## 1 · Purpose & Scope

The **Channel Extension** defines attribution and signatures for a grouping of playlists: a persistent feed of playlist URLs, attributed to a publisher, with rich metadata. Publishers have used channels for, among others:

- **Multi-curator exhibitions** with shared or distributed authorship
- **Publisher attribution** for institutions, galleries, and collectives
- **Feeds at different levels**: one channel per platform, per gallery or organizer, or per exhibition

The extension does not define at what level a publisher groups, or how a player or catalog displays or nests channels. Those are the publisher's and the consumer's choices.

Channels are self-contained documents: ordered playlist URLs with publisher attribution and optional curator credit. They add no requirements to DP-1 core playlists and remain fully compatible with existing DP-1 v1.0.0+ implementations.

### 1.1 Relationship to Core DP-1

- **Builds on:** DP-1 core playlists and the Feed API
- **Transport:** Delivered as signed JSON per DP-1 §7.1 (via HTTP/IPFS/offline, §8)
- **Authority:** Channel signature covers the channel object; individual playlists maintain their own signatures
- **Signing (channels):** Conforming players **MUST** verify at least one signature with role `feed` and at least one with role `publisher` before treating a channel as valid (§5.2). The JSON Schema does not enforce which roles appear in `signatures`; it only validates structure and allowed `role` values.
- **Versioning:** Additive extension, compatible with DP-1 v1.0.0+ (does not require core protocol changes)

---

## 2 · Terminology

| Term | Definition |
|:-----|:-----------|
| **Channel** | A persistent feed of playlists, attributed to a publisher, optionally with channel-level curators. |
| **Publisher** | The entity responsible for distributing the channel (e.g., gallery, institution, collective). |
| **Curator** | Individual or entity credited for the channel as a whole. Channels support multiple curators. Credit for the works in a playlist belongs on that playlist's `curators` (Playlist Extension §3.2). |

---

## 3 · Channel Schema

A channel is an ordered list of playlist URLs plus attribution metadata. All fields beyond that list are **optional** and backward-compatible.

### 3.1 Channel JSON

```json
{
  "id": "385f79b6-a45f-4c1c-8080-e93a192adccc",
  "slug": "generative-geometry-2025",
  "title": "Generative Geometry",
  "version": "1.0.0",
  
  "curators": [
    {
      "name": "Alice Example",
      "key": "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH",
      "url": "https://alice.example.com"
    },
    {
      "name": "Bob Collaborator",
      "key": "did:key:z6Mkf5rGMoatrSj1f4CyvuHBeXJELe9RPdzo2rqqC2DoEvwW"
    },
    {
      "name": "Guest Curator",
      "key": "did:key:z6Mkf5rGMoatrSj1f4CyvuHBeXJELe9RPdzo2rqqC2DoEvwW"
    }
  ],
  
  "publisher": {
    "name": "Example Institution",
    "key": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
    "url": "https://example.com"
  },
  
  "summary": "Exploring procedural form through generative algorithms…",
  "coverImage": "ipfs://bafybeig.../cover.jpg",
  
  "playlists": [
    "https://feed.example.com/geom-p1/playlist.json",
    "https://feed.example.com/geom-p2/playlist.json"
  ],
  
  "created": "2025-05-20T00:00:00Z",
  
  "signatures": [
    {
      "alg": "ed25519",
      "kid": "did:key:z6Mkj3sR9KqWxYBBWHut3Hfadd9jSwuBV8xRoAnwWsdvkpQA",
      "ts": "2025-10-17T11:45:00Z",
      "payload_hash": "sha256:0f4c0d87a1b2c3d4e5f6071829a1b2c3d4e5f6071829a1b2",
      "role": "feed",
      "sig": "W1a6bW8sNd6kIqM1R1c0wfHAs2l4iWuJwPw2j7Bp8eT"
    },
    {
      "alg": "ed25519",
      "kid": "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH",
      "ts": "2025-10-17T12:00:00Z",
      "payload_hash": "sha256:0f4c0d87a1b2c3d4e5f6071829a1b2c3d4e5f6071829a1b2",
      "role": "curator",
      "sig": "X2b7cX2sOe7lJrN2R2d1xgIBt2m5jXvKxQx3k8Cq9fU"
    },
    {
      "alg": "ed25519",
      "kid": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
      "ts": "2025-10-17T12:15:00Z",
      "payload_hash": "sha256:0f4c0d87a1b2c3d4e5f6071829a1b2c3d4e5f6071829a1b2",
      "role": "publisher",
      "sig": "Y7d3aY9tPf2mKsO3S5e2yhJCu3n6kYwLyRy4l9Dr0gV"
    }
  ]
}
```

### 3.2 Field Reference

#### Core Fields (from DP-1 §15)

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `id` | string (UUID) | **REQUIRED** | Unique identifier for the channel. |
| `slug` | string | **REQUIRED** | URL-friendly identifier (lowercase, hyphens). |
| `title` | string | **REQUIRED** | Display name (1-200 characters). |
| `version` | string | **REQUIRED** | Channel extension version (SemVer, e.g., `"1.0.0"`). |
| `created` | string (ISO 8601) | **REQUIRED** | Channel creation timestamp (UTC). |
| `playlists` | array of strings | **REQUIRED** | Ordered array of playlist URLs or identifiers. |
| `signatures` | array of objects | **REQUIRED** | Multi-signature chain per DP-1 §7.1. Legacy `signature` field supported but deprecated. |

#### Extended Fields (Channel Extension)

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `curators` | array of objects | OPTIONAL | Array of curator entities. See §3.3. |
| `publisher` | object | OPTIONAL | Publisher entity. See §3.3. |
| `summary` | string | OPTIONAL | Channel description or curatorial statement (1-2000 characters). |
| `coverImage` | string (URI) | OPTIONAL | Channel cover image. Supports `ipfs://`, `https://`, `ar://` URIs. |


### 3.3 Entity Format (Curators & Publisher)

Both `curators` and `publisher` use the **Entity** model defined once in the core Ref Manifest schema (`schemas/ref-manifest.json`, `$defs/Entity`; prose in Ref Manifest §4.2). It is the same model the Playlist Extension uses for curators and note authors and the Ref Manifest uses for `metadata.artists[]`, so a curator or publisher carries the same profile fields as an artist.

**Entity Object:**

```json
{
  "name": "Entity Name",
  "key": "did:key:z6Mk...",
  "location": "City, Country",
  "links": [ { "type": "profile", "url": "https://example.com" } ]
}
```

**Entity Object Fields:**

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `name` | string | **REQUIRED** | Full name; also what is displayed when `alias` is absent. MAY be empty (wallet-based publishers can emit the signing identity unnamed); consumers MUST NOT reject a document over an empty name. |
| `alias` | string | OPTIONAL | Display name: the name the entity goes by. Consumers SHOULD display `alias`, else `name`, else `key`. A producer SHOULD publish a differing full name only with consent (Ref Manifest §4.2). |
| `key` | string | OPTIONAL | Verifiable identity in DID format (e.g., `did:key:z6Mk...`). Informational only (§5.3). |
| `role` | string | OPTIONAL | `artist`, `curator`, `partner`, `sponsor`, `publisher` or `other`. Omitted, the role follows the position: `curators[]` is curator, `publisher` is publisher. A partner presenting the channel is listed in `curators[]` with `role: "partner"`. |
| `id`, `slug`, `addresses`, `avatar`, `biographies`, `links`, `location` | — | OPTIONAL | As in Ref Manifest §4.2. |
| `ref` | string (URI) | OPTIONAL | Signed profile of the entity, not hash-pinned (core [profile.md](../../core/v1.2.0/profile.md)). This extension still uses the v1.1.0 Entity, which does not declare `ref`, so the schema accepts it unchecked: neither its type nor the `id` it needs is validated here. A producer **MUST** still write `id` (a UUID) beside it, and a consumer **MUST NOT** follow a `ref` without `id` (core profile.md §4.1). The inline fields are the fallback. |
| `url` | string | OPTIONAL | **Deprecated.** Single profile URL; write a `links` entry of type `profile` or `website` instead. |

**Curators:**
- Array of entity objects
- Supports multiple curators per channel

```json
"curators": [
  {
    "name": "Alice Example",
    "key": "did:key:z6MkpTHR...",
    "url": "https://alice.example.com"
  },
  {
    "name": "Bob Collaborator",
    "key": "did:key:z6Mkf5rG..."
  }
]
```

**Publisher:**
- Single entity object
- Represents the organization or individual distributing the channel

```json
"publisher": {
  "name": "Example Institution",
  "key": "did:key:z6MkhaXg...",
  "url": "https://example.com"
}
```

---

## 4 · Transport & Distribution

Channels follow DP-1 transport requirements (§8):

### 4.1 HTTP Distribution

```http
GET /api/v1/channels/generative-geometry-2025 HTTP/2
Host: feed.example.com
Accept: application/json

HTTP/2 200 OK
Content-Type: application/json
Content-Length: 2048
Cache-Control: public, max-age=3600

{ ... channel JSON ... }
```

**Requirements:**
- **MUST** support HTTP/1.1 and HTTP/2
- **MUST** use TLS 1.2+ for HTTPS
- **SHOULD** support byte-range requests (`Range: bytes=`)
- **SHOULD** include appropriate `Cache-Control` headers

### 4.2 IPFS Distribution

Channels **MAY** be distributed via IPFS:

```
ipfs://bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi
```

**Requirements:**
- Use CIDv1 with SHA-256 for content addressing
- Gateway access via `https://ipfs.io/ipfs/<CID>` **MUST** be supported
- Native libp2p access is **OPTIONAL**

### 4.3 Offline Distribution

Channels **MAY** be distributed offline:

- File URIs: `file:///path/to/channel.json`
- UNC paths: `\\server\share\channels\example.json`
- Bundled with DP-1 capsules (`.dp1c`)

---

## 5 · Security & Signatures

### 5.1 Channel Signatures

Channels **MUST** be signed per DP-1 §7.1 (multi-signature chain model for DP-1 v1.1.0+).

**Canonical form:**
- JSON Canonicalization Scheme (JCS, RFC 8785)
- UTF-8 encoding (no BOM)
- LF line terminators
- Excludes `signature` and `signatures` fields

**Signature coverage:**
- Channel signature covers the **entire channel object**
- Individual playlists maintain **separate signatures**
- Signature does **not** transitively cover linked playlists

### 5.2 Multi-Party Signing

Channels support multiple signatures with distinct roles. The `role` value **MUST** be one of: `curator`, `feed`, `agent`, `institution`, `licensor`, or `publisher`. The machine-readable schema validates each signature object and this `role` enum only; it does **not** require that any particular roles be present in the `signatures` array.

**Player verification** (below) is normative for acceptance: a conforming player **MUST** successfully verify at least one signature whose role is `feed` (the feed operator hosting the channel) and at least one whose role is `publisher` (the channel publisher). Producers **SHOULD** include those signatures (and **SHOULD** align `signatures[].kid` with the corresponding keys, e.g. `publisher.key` for the publisher signature) so that conforming players accept the channel.

```json
"signatures": [
  {
    "alg": "ed25519",
    "kid": "did:key:z6Mk...",
    "role": "feed",
    "ts": "2025-10-17T12:00:00Z",
    "payload_hash": "sha256:...",
    "sig": "..."
  },
  {
    "alg": "ed25519",
    "kid": "did:key:z6Mk...",
    "role": "publisher",
    "ts": "2025-10-17T12:05:00Z",
    "payload_hash": "sha256:...",
    "sig": "..."
  }
]
```

**Verification requirements (player behavior; not expressed in JSON Schema):**
- Players **MUST** verify at least one signature with role `"feed"`.
- Players **MUST** verify at least one signature with role `"publisher"`.
- Players **SHOULD** verify all signatures present.
- Players **MAY** establish role-specific trust policies.

See DP-1 §7.1 for complete signature specification.

### 5.3 Key Management

**Entity keys:**
- Entities (curators and publisher) **SHOULD** include `key` with a DID-based identifier when they have one; `key` is optional, so a curator or partner without a DID is named by `name` and `links`
- Entity keys in `curators[].key` and `publisher.key` are **informational only** (not used for signature verification)
- Actual signature verification uses `signatures[].kid` per DP-1 §7.1
- Entity keys establish identity claims; signature keys establish authority

---

## 6 · Feed API Integration

Channels extend the DP-1 Feed API (§15) with additional endpoints.

### 6.1 List Channels

```http
GET /api/v1/channels?publisher=example-institution&limit=20
```

**Query parameters:**

| Parameter | Type | Description |
|:----------|:-----|:------------|
| `publisher` | string | Filter by publisher slug. |
| `curator` | string | Filter by curator name. |
| `limit` | integer | Results per page (default: 50, max: 100). |
| `offset` | integer | Pagination offset. |

**Response:**
```json
{
  "total": 42,
  "limit": 20,
  "offset": 0,
  "channels": [
    {
      "id": "385f79b6-a45f-4c1c-8080-e93a192adccc",
      "slug": "generative-geometry-2025",
      "title": "Generative Geometry",
      "publisher": {
        "name": "Example Institution",
        "key": "did:key:z6Mk..."
      },
      "curators": [
        {
          "name": "Alice Example",
          "key": "did:key:z6Mk..."
        }
      ],
      "coverImage": "ipfs://...",
      "playlistCount": 3,
      "created": "2025-05-20T00:00:00Z"
    }
  ]
}
```

### 6.2 Get Channel Details

```http
GET /api/v1/channels/generative-geometry-2025
```

**Response:** Full channel JSON (as defined in §3.1)

### 6.3 Backward Compatibility

- Channels are additive: players without channel support ignore them and keep playing plain playlists
- Historical note: channels began as a superset of the since-removed playlist-group object (DP-1 ≤ v1.1.0 §15.2, zero production usage). The legacy-support requirement was dropped with it.

---

## 7 · Use Cases & Examples

### 7.1 Multi-Curator Exhibition

**Scenario:** Three curators collaborate on a thematic exhibition.

```json
{
  "id": "b1c2d3e4-...",
  "slug": "digital-frontiers-2025",
  "title": "Digital Frontiers",
  "version": "1.0.0",
  
  "publisher": {
    "name": "Contemporary Art Collective",
    "key": "did:key:z6Mk..."
  },
  
  "curators": [
    {
      "name": "Alice Example",
      "key": "did:key:z6Mk...",
      "url": "https://alice.example.com"
    },
    {
      "name": "Bob Collaborator",
      "key": "did:key:z6Mk..."
    },
    {
      "name": "Charlie Guest",
      "key": "did:key:z6Mk..."
    }
  ],
  
  "summary": "Exploring the boundaries of digital expression...",
  "playlists": [
    "https://feed.example.com/df-section1/playlist.json",
    "https://feed.example.com/df-section2/playlist.json"
  ],
  
  "created": "2025-06-01T00:00:00Z",
  "signatures": [...]
}
```

### 7.2 Institutional Exhibition Series

**Scenario:** Museum publishes a series of related exhibitions.

```json
{
  "id": "c2d3e4f5-...",
  "slug": "museum-digital-collection",
  "title": "Digital Collection 2025",
  "version": "1.0.0",
  
  "publisher": {
    "name": "National Museum of Digital Art",
    "key": "did:key:z6Mk...",
    "url": "https://nmda.example.com"
  },
  
  "curators": [
    {
      "name": "Museum Curatorial Team",
      "key": "did:key:z6Mk..."
    }
  ],
  "summary": "Our annual digital art exhibition series...",
  
  "playlists": [
    "https://feed.nmda.example.com/generative/playlist.json",
    "https://feed.nmda.example.com/photography/playlist.json",
    "https://feed.nmda.example.com/interactive/playlist.json"
  ],
  
  "coverImage": "ipfs://bafybeig.../series-cover.jpg",
  "created": "2025-01-01T00:00:00Z",
  "signatures": [...]
}
```

---

## 8 · Implementation Guidelines

### 8.1 Player Support

**Minimum requirements:**
- Parse and display channel metadata (`title`, `publisher`, `curators`)
- Load and render linked playlists in order
- Verify channel signatures per DP-1 §7.1 and **MUST** accept a channel only if verification succeeds for at least one signature with role `"feed"` and at least one with role `"publisher"` (§5.2)
- Handle missing optional fields gracefully

**Recommended features:**
- Display cover images and summaries
- Show curator information with links
- Cache channel metadata

**Optional enhancements:**
- Publisher branding integration
- Multi-curator attribution UI
- Social sharing with channel metadata

### 8.2 Feed Operator Support

**Publishing channels:**
1. Create channel JSON per §3.1
2. Sign channel per DP-1 §7.1; **SHOULD** include at least one signature with role `feed` (feed operator) and one with role `publisher` (channel publisher) so conforming players (§5.2) accept the channel
3. Host at predictable URL (e.g., `/api/v1/channels/{slug}`)
4. Implement discovery endpoints (§6.1)
5. Provide JWKS endpoint for key verification

**Best practices:**
- Use content-addressed URIs (`ipfs://`) for immutable assets
- Include `Cache-Control` headers for HTTP distribution
- Version channels explicitly (`version` field)

---

## 9 · Compliance & Testing

### 9.1 Extension Badge: "DP-1 Channel v1.0"

**Requirements:**
- Parse and display all required channel fields
- Verify channel signatures per DP-1 §7.1, including at least one valid `feed` and one valid `publisher` signature (§5.2)
- Render linked playlists correctly
- Handle missing optional fields gracefully
- Pass reference test suite (10+ sample channels)

### 9.2 Test Suite

**Test scenarios:**
- Single curator with verifiable identity
- Multi-curator channels
- Publisher-attributed channels
- Channel signature verification (including required `feed` and `publisher` roles)
- Feed API queries with filtering

---

## 10 · Versioning & Future Extensions

### 10.1 Semantic Versioning

Channel extension follows SemVer:
- **Major:** Breaking changes to schema or behavior
- **Minor:** Additive features, backward-compatible
- **Patch:** Bug fixes, clarifications, editorial changes

Current version: **1.1.0**

### 10.2 Proposed Future Features

**Potential v0.2.0 additions:**
- Channel-level scheduling metadata
- Cross-channel references
- Enhanced analytics/tracking fields
- Playlist ordering strategies (shuffle, personalized)

**Potential v1.2.0 changes:**
- Production-ready status after community feedback
- Finalized compliance badge requirements
- Reference implementation validation

---

## 11 · Governance

### 11.1 Extension Stewardship

- **Maintained by:** Feral File (2025-2026)
- **Community input:** GitHub discussions and pull requests
- **Versioning:** Aligned with DP-1 core release cycle

### 11.2 Proposing Changes

1. Open GitHub issue with proposal
2. Community discussion (minimum 2 weeks)
3. Reference implementation (for breaking changes)
4. Steering committee review (if applicable)
5. Version bump and publication

---

## 12 · References

- **DP-1 Core Specification:** `/docs/spec.md`
- **DP-1 Playlist Extension:** `/docs/extension/playlist.md`
- **DID Core Specification:** https://www.w3.org/TR/did-core/
- **RFC 8785 (JCS):** https://www.rfc-editor.org/rfc/rfc8785
- **JSON Schema Draft 2020-12:** https://json-schema.org/

---

## 13 · Changelog

### v1.1.0 (2026-10-29)

**Core Entity gains `alias` (2026-11-30):** curators and the publisher may carry `alias`, the name they go by, with `name` as their full name (§3.3; Ref Manifest §4.2, added in place to core v1.2.0). Consumers SHOULD display `alias` when present, else `name`; a consumer built before this displays `name`, so a producer SHOULD publish a differing full name only with consent. No `$id` or version change. The channel schema references the frozen v1.1.0 `$defs/Entity`, which does not declare `alias`, so the channel schema declares `alias` itself on its `$defs/Entity` (a non-empty string), and a channel entity with an empty or non-string `alias` is refused, as in playlists. A channel without an `alias` member validates as before.

**Editorial clarification (2026-10-30):** §1 and §2 say what a channel is in the terms the schema and §5.2 already use: a publisher's grouping of playlists, signed by that publisher. A channel was defined as "curator-authored" and its purpose listed "branded feeds" and a publisher → exhibition → playlist hierarchy, which read as if grouping playlists under a channel claimed curatorial authorship over them and as if a channel sat at one level. Curator credit for a playlist's works stays on that playlist's `curators`; channel-level `curators` credit the channel as a whole. No schema change; every channel valid before stays valid.

**One Entity model for curators, partners and publishers.** `curators[]` and `publisher` now reference the **Entity** model defined once in the core Ref Manifest schema (§3.3), so a curator, partner or publisher carries the same fields as `metadata.artists[]`: optional `role`, `location`, `addresses`, `avatar`, `biographies` and `links`. `key` relaxes from **MUST** to **SHOULD** (§5.3), so a partner organization that has no DID can still be named.

Additive and loosening for documents: every channel valid under v1.0.0 stays valid, and a document that uses none of the new fields may keep declaring `"version": "1.0.0"`. Two costs for consumers — a validator built on the v1.0.0 shape rejects a channel with a keyless entity, and `schema.json` is no longer self-contained, so compiling it requires resolving `https://dp1.feralfile.com/schemas/v1.1.0/ref-manifest.json`.

**Why the version moved.** v1.0.0 was self-contained: resolving its `$id` fully determined what a channel document had to satisfy. Referencing the core Ref Manifest changes that permanently — the core schema is edited in place under an unchanged `$id`, so every later additive edit to its `Entity`, `Link` or `Thumbnail` definitions would also change what validates under this extension's identifier, with nothing here to signal it. A released `$id` has to keep denoting stable content, so the live `$ref` is adopted under a new version and `$id` (`.../extensions/channels/v1.1.0/schema.json`) rather than grafted onto the published one. v1.0.0's content stands as published.

### v1.0.0 (2026-03-11)

**Initial stable release of Channel Extension.**

**Normative clarification (2026-05-20):** Conforming players **MUST** verify at least one signature with role `feed` and at least one with role `publisher` (§5.2). This requirement is specified in prose and is **not** enforced by `schema.json`.

**Core Features:**
- Self-contained channel schema (ordered playlist URLs + attribution)
- Unified entity format for curators and publisher (`name`, `key`, optional `url`)
- Multi-curator support with verifiable identities (DID-based)
- Publisher attribution for institutions and collectives
- Multi-signature support (aligned with DP-1 v1.1.0)

**Channel Fields:**
- `version` (required, SemVer format)
- `curators` (array of entity objects)
- `publisher` (entity object)
- `summary` (1-2000 characters)
- `coverImage` (URI)
- `updated` (ISO 8601 timestamp)

**Feed API Integration:**
- List channels endpoint: `GET /api/v1/channels`
- Get channel details: `GET /api/v1/channels/{slug}`
- Query parameters: publisher, curator, limit, offset

**Compliance:**
- Extension badge: "DP-1 Channel v1.0"
- Test suite with 10+ scenarios

**Entity Format:**
- All entities use unified format
- `name` and `key` required
- `url` optional
- No implicit string format for curators

---

## Appendix A · JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://feralfile.com/schemas/dp1-channel-1.0.0.json",
  "title": "DP-1 Channel Extension",
  "description": "Channel schema for collaborative, persistent feeds",
  "type": "object",
  "required": ["id", "slug", "title", "version", "created", "playlists", "signatures"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid"
    },
    "slug": {
      "type": "string",
      "pattern": "^[a-z0-9-]+$"
    },
    "title": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200
    },
    "version": {
      "type": "string",
      "pattern": "^\\d+\\.\\d+\\.\\d+$"
    },
    "curators": {
      "type": "array",
      "items": {
        "$ref": "https://dp1.feralfile.com/schemas/v1.1.0/ref-manifest.json#/$defs/Entity"
      }
    },
    "publisher": {
      "$ref": "https://dp1.feralfile.com/schemas/v1.1.0/ref-manifest.json#/$defs/Entity"
    },
    "summary": {
      "type": "string",
      "minLength": 1,
      "maxLength": 2000
    },
    "coverImage": {
      "type": "string",
      "format": "uri"
    },
    "playlists": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string"
      }
    },
    "created": {
      "type": "string",
      "format": "date-time"
    },
    "signatures": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["alg", "kid", "ts", "payload_hash", "role", "sig"],
        "properties": {
          "alg": { "type": "string" },
          "kid": { "type": "string" },
          "ts": { "type": "string", "format": "date-time" },
          "payload_hash": { "type": "string" },
          "role": { "type": "string" },
          "sig": { "type": "string" }
        }
      }
    }
  }
}
```

---

*This specification is maintained as part of the DP-1 protocol ecosystem. For questions, feedback, or contributions, please visit the project repository or contact the maintainers.*
