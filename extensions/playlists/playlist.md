# DP-1 Playlist Extension (v0.2.0)

*Extensions to DP-1 playlists for dynamic item fetching, enhanced metadata, and time-based scheduling.*

**Specification version:** 0.2.0  
**Status:** Draft Extension  
**DP-1 compatibility:** v1.0.0+  
**Published:** 2026-03-11  
**Updated:** 2026-12-15

---

## 1 · Purpose & Scope

The **Playlist Extension** provides the following enhancements to DP-1 playlists:

1. **Dynamic Query**: Machine-executable interface for fetching playlist items dynamically from external indexers
2. **Enhanced Metadata**: Additional fields for curators, summary, and cover images
3. **Note (experimental)**: Optional intermission card with short artist-authored text, shown before the playlist or before an item
4. **displayAt Scheduling**: Optional time-based filtering so conforming implementations play only items that are eligible at a given time (for example, Daily-style one artwork per day)
5. **Inline Manifest**: Optional inline carriage of the standardized Ref Manifest on a `PlaylistItem`, for playlists with nowhere to host a `ref`
6. **Visibility**: Optional signed request that directories leave a playlist out of their listings, for playlists shared by address only
7. **Satellites**: Optional signed list of smaller playlists published around this one — a burn record, a memento run, a catalog or launch-party edition — rendered as labeled sections of this playlist's page rather than as shows of their own

These extensions enable playlists to transition from static collections to live, personalized feeds while maintaining backwards compatibility with DP-1 core.

### 1.1 Relationship to Core DP-1

- **Extends:** Playlist schema (DP-1 §3)
- **Transport:** Standard DP-1 transport (§8)
- **Signatures:** Covered by DP-1 playlist signatures (§7.1)
- **Versioning:** Independent extension versioning

---

## 2 · Terminology

| Term | Definition |
|:-----|:-----------|
| **Dynamic Query** | Machine-executable configuration for fetching playlist items from external indexers in real-time. |
| **Resolution Profile** | Versioned interface contract defining request/response format (e.g., `graphql-v1`, `https-json-v1`). |
| **Template Variable** | Placeholder in query configuration that gets hydrated with runtime data (e.g., `{{viewer_address}}`). |
| **Indexer** | External service providing blockchain data or content discovery via standardized query interfaces. |
| **Entity Format** | The one DP-1 structure for a person or organization — artists, curators, partners, publishers, note authors. Defined in the core Ref Manifest (refVersion 1.5.0, §4.2). |
| **Note** | Optional intermission object (`text`, optional `duration`, `title`, `author`). Experimental; may be removed or changed in a later version. |
| **Intermission** | A dedicated player screen or page that shows the note before the playlist starts or before an individual item loads. |
| **displayAt** | Optional ISO 8601 datetime on a playlist item indicating when that item becomes eligible for playback. When present on any item in the list, displayAt scheduling (§3.5) activates automatically. |
| **Display locale** | The local timezone and clock of the display that presents the playlist; authority for timezone-less `displayAt` values (not the casting client). |
| **Inline Manifest** | A complete DP-1 Ref Manifest document carried directly on a `PlaylistItem` as `inlineManifest`, instead of behind a `ref` URL. Same schema, same validation. |
| **Rendition** | Another encoding or delivery of the work an item presents, such as an HLS stream of a video, listed in the item's `renditions[]`. `source` stays the default. |
| **Visibility** | Optional playlist-level string saying whether directories may list the playlist: `public` (the default) or `unlisted`. A listing request, not access control. |
| **Directory** | Any endpoint that enumerates playlists the client did not name: a feed's playlist list (core §15), a list filtered by curator, an item list that spans playlists, search, a sitemap. Fetching one playlist by its address is not a directory. |
| **Satellite** | A smaller playlist published around another one — a burn record, a memento run, a catalog or launch-party edition — named on its parent via `satellites[]` and rendered as a labeled section of the parent's page by a consumer that implements §3.8. Remains a complete, independent playlist and a member of `channel.playlists[]` in its own right; `satellites[]` only changes how a browsing consumer that implements it presents the satellite. |

---

## 3 · Extended Playlist Schema

### 3.1 Playlist JSON with Extensions

```json
{
  "dpVersion": "1.0.0",
  "id": "385f79b6-a45f-4c1c-8080-e93a192adccc",
  "title": "Generative Geometry: Part 1",
  "slug": "generative-geometry-part-1",
  "created": "2025-06-01T00:00:00Z",
  
  "curators": [
    {
      "name": "Guest Curator",
      "key": "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH",
      "url": "https://guest-curator.example.com"
    }
  ],
  "summary": "Part 1 explores fundamental geometric forms through algorithmic processes…",
  "coverImage": "ipfs://bafybeig.../p1-cover.jpg",

  "note": {
    "text": "Rhythm and stillness are paired—treat the pauses as part of the work.",
    "duration": 15
  },

  "dynamicQuery": {
    "profile": "graphql-v1",
    "endpoint": "https://indexer.example.com/graphql",
    "query": "query { works(seriesId: {{series_id}}) { id title source duration provenance { contract { chain chainId address tokenId } } } }",
    "responseMapping": {
      "itemsPath": "data.works",
      "itemSchema": "dp1/1.0"
    }
  },
  
  "items": [...],
  "signatures": [...]
}
```

### 3.2 Extended Field Reference

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `curators` | array of objects | OPTIONAL | Playlist-specific curators (who curated this playlist). Uses entity format (§3.3). |
| `summary` | string | OPTIONAL | Playlist description (1-2000 characters). |
| `coverImage` | string (URI) | OPTIONAL | Playlist cover image. Supports `ipfs://`, `https://`, `ar://` URIs. |
| `note` | object | OPTIONAL | Intermission card shown **before the playlist begins**. See §3.4. **Experimental.** |
| `openAt` | string (ISO 8601 subset) | OPTIONAL | When this playlist's own subject became public — an exhibition's opening, a collection's release. Same wire shape as item-level `displayAt` (§3.5.2: local datetime or absolute `date-time`, date-only rejected), **not** the same mechanism: `openAt` sets no eligibility and starts no timer, it is a fact for ordering and display. See the note after this table. |
| `links` | array of objects | OPTIONAL | Editorial content about the playlist — articles, events, news — in the order to show them. Each entry is a Ref Manifest `Link` (same type enum as everywhere else `Link` is used — `website`, `twitter`, `instagram`, `profile`, `publication`, `article`, `event`, `news`, `other` — plus `url` and optional `title`, `date`, `thumbnail`, `authors`). References only: the content stays at the URL — but the card a consumer draws travels with the entry. See §3.3.1. |
| `dynamicQuery` | object | OPTIONAL | Dynamic item fetching configuration. See §4. |
| `visibility` | string | OPTIONAL | Whether directories may list the playlist: `public` (default when absent) or `unlisted`. See §3.7. |
| `satellites` | array of `$defs/Satellite` | OPTIONAL | Smaller playlists published around this one, named here on the parent and rendered as sections of this playlist's page. Does not affect `channel.playlists[]` membership or ordering. See §3.8. |

Playlist items **MAY** include an optional `note` field with the same object shape; when present, players **SHOULD** show that intermission **before loading that item** (after any prior item or intermission). Items **MAY** also include an optional top-level `displayAt` datetime (same level as `source`, **not** inside `display`). Items **MAY** also include an optional `renditions` array (§3.9). These fields are **not** part of canonical DP-1 core; they are defined only by this extension. In JSON Schema, item-level `note` and `displayAt` are validated by an **`allOf` overlay**: `extensions/playlists/schema.json` adds optional `properties.items.items.properties.note` and `properties.items.items.properties.displayAt` (see Appendix A), composed with `extensions/playlists/bundles/playlist-core-v1.2.0.json` via `playlist_with_extension.json`—the bundle’s `PlaylistItem` definition is not forked for these fields.

**`openAt` is not displayAt Scheduling.** §3.5 is an item-level mechanism: it activates only when the current playlist's item list contains at least one item with a `displayAt`, and it governs which items are eligible to play right now. A playlist's own `openAt` sits one level up and means something simpler — the real-world date the playlist's subject became public — and participates in none of that: it triggers no activation, gates no item, starts no timer. The two fields share a wire shape (`$defs/DisplayAt`: local or absolute datetime, date-only rejected) because they are both dates DP-1 needs to parse the same way, not because they are the same mechanism. A consumer that implements §3.5 and sees a playlist-level `openAt` **MUST NOT** treat it as a scheduling input.

### 3.3 Entity Format (Curators)

This extension uses the **Entity** model defined once in the core Ref Manifest schema (`schemas/ref-manifest.json`, `$defs/Entity`; prose in Ref Manifest §4.2) — the same model the Channel Extension uses for curators and publishers and the Ref Manifest uses for `metadata.artists[]`. A curator therefore carries the same profile fields as an artist.

**Entity Object:**

```json
{
  "name": "Curator Name",
  "key": "did:key:z6Mk...",
  "location": "City, Country",
  "avatar": { "uri": "https://curator.example.com/avatar.jpg" },
  "biographies": [ { "text": "One paragraph..." } ],
  "links": [ { "type": "profile", "url": "https://curator.example.com" } ]
}
```

**Entity Object Fields:**

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `name` | string | **REQUIRED** | Full name; also what is displayed when `alias` is absent. MAY be empty (wallet-based publishers can emit the signing identity unnamed); consumers MUST NOT reject a document over an empty name. |
| `alias` | string | OPTIONAL | Display name: the name the entity goes by. Consumers SHOULD display `alias`, else `name`, else `key`. A producer SHOULD publish a differing full name only with consent (Ref Manifest §4.2). |
| `key` | string | OPTIONAL | Verifiable identity in DID format (e.g., `did:key:z6Mk...`). Informational only — signatures carry their own `kid`. |
| `role` | string | OPTIONAL | `artist`, `curator`, `partner`, `sponsor`, `publisher` or `other`. Omitted in `curators[]`, the entity is a curator; a partner presenting the show is listed in `curators[]` with `role: "partner"`. |
| `id`, `slug`, `addresses`, `avatar`, `biographies`, `links`, `location` | — | OPTIONAL | As in Ref Manifest §4.2. |
| `ref` | string (URI) | OPTIONAL | Signed profile of the entity, not hash-pinned (core [profile.md](../../core/v1.2.0/profile.md)). Requires `id`, a UUID. The inline fields are the fallback. |
| `url` | string | OPTIONAL | **Deprecated.** Single profile URL; write a `links` entry of type `profile` or `website` instead. |

In the Playlist Extension, this entity shape is used by `curators[]` and by `note.author` (§3.4).

**Example:**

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
  },
  {
    "name": "Example Art Museum",
    "role": "partner",
    "links": [ { "type": "website", "url": "https://museum.example.org" } ]
  }
]
```

#### 3.3.1 Links

`links` lists editorial content about the playlist — a curatorial essay, an opening event, an announcement — as Ref Manifest `Link` objects, in the order a consumer shows them. `title` labels the entry and `date` (RFC 3339 date-time) dates it — when an article was published, when an event starts. `thumbnail` is the image the entry is shown with, in the same `Thumbnail` shape as everywhere else in DP-1 (`uri`, optional `w`, `h`, `sha256`); its `w` and `h` let a consumer reserve the space before the image loads. `authors` credits who wrote or presented the content, as Entity entries. The content itself stays at `url`; a playlist carries references, not the text.

The split is between the card and the content. A consumer renders the card — image, title, date, byline — and it has nothing to fall back on if a field is missing: `url` is a page to fetch and parse, which a player is not expected to do. So a producer that holds a cover or a byline **SHOULD** emit `thumbnail` and `authors`; one that holds neither omits them, and the consumer renders what is there rather than guessing. The text behind the link is never carried: that is the line `links[]` does not cross.

`type` is the one `Link.type` enum defined once in the core Ref Manifest schema (`$defs/Link`) and used unchanged everywhere a `Link` appears — artist and curator profiles, playlist `links`. It is not narrowed at the playlist level, so the same nine values (`website`, `twitter`, `instagram`, `profile`, `publication`, `article`, `event`, `news`, `other`) are valid here too; `article`, `event` and `news` are the ones a playlist's own editorial content is expected to use, but a producer MAY reuse `website`/`profile`/`publication` etc. when that is the better fit (for example, crediting a presenting institution's own site in the same list), and consumers MUST accept any of the nine.

```json
"links": [
  { "type": "article", "url": "https://example.com/journal/essay", "title": "Curatorial essay", "date": "2026-10-01T00:00:00Z" },
  { "type": "event", "url": "https://example.com/events/opening", "title": "Opening night", "date": "2026-10-10T19:00:00-04:00" }
]
```

### 3.4 Note (experimental intermission)

The **`note`** object is an **optional** intermission card: short, **artist-authored** text that can travel with the show. It is meant for moments **between works** (a label, caption, or interlude), **not** for social-style threads or comments.

**Status:** This feature is **experimental**. It **MAY** be revised, narrowed, or **deprecated in a future Playlist Extension version**. Players and publishers **SHOULD** treat it as best-effort and avoid hard dependencies on long-term stability.

**Object shape:**

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `text` | string | **REQUIRED** | Body copy for the intermission (1–500 characters). |
| `duration` | number (seconds) | OPTIONAL | How long the intermission page stays visible **before** the player continues. **Default: 20** when omitted. **MUST** be greater than zero when present. |
| `title` | string | OPTIONAL | Heading shown above `text` (1–200 characters). |
| `author` | object | OPTIONAL | Who wrote the text, as an Entity (§3.3). Omitted, the note is the curators' own. |

**Playlist-level `note`:** When present, players **SHOULD** render a **dedicated intermission page** (full-screen or player-defined “card”) **before** starting playback of the playlist body (including before the first static or dynamic item), for the effective duration.

**Item-level `note`:** When present on a `PlaylistItem`, players **SHOULD** render the intermission **before loading or displaying that item’s** `source`, for the effective duration, then proceed with the item as usual.

**Presentation:** Rendering (typography, progress, skip affordances) is **implementation-defined**. Players **MAY** allow the viewer to dismiss or skip early unless a future specification adds stricter rules.

**Example (item with note):**

```json
{
  "title": "Study in Blue",
  "source": "https://example.com/art/blue.html",
  "note": {
    "text": "Painted in 2024; the loop references early net art palettes.",
    "duration": 20
  }
}
```

### 3.5 displayAt Scheduling

Time-based scheduling lets a playlist carry its full catalog (including archive and future items) while only playing items that are eligible at the current time. This supports Daily-style playlists (one artwork per day).

**Favorites / non-scheduled copies:** When copying an item from a displayAt-scheduled playlist into a playlist that should play without time filtering (for example Favorites), the implementation **SHOULD** strip `displayAt` from the copied item.

**Signatures:** Signature verification **MUST** use the **full, unmodified** playlist document (including archive and future items) per §5 / DP-1 §7.1.

#### 3.5.1 Automatic activation

displayAt scheduling activates automatically whenever the current playlist item list contains at least one item with a `displayAt` field. When no item has `displayAt`, play all items normally (core behavior).

```json
{
  "title": "Daily",
  "items": [ ... ]
}
```

#### 3.5.2 Item-level `displayAt`

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `displayAt` | string (ISO 8601 subset) | OPTIONAL | When this item becomes eligible for playback. Accepted wire forms: local datetime with seconds and no timezone (`YYYY-MM-DDThh:mm:ss[.frac]`), or absolute RFC 3339 `date-time` (with `Z` or numeric offset with colon, e.g. `+07:00`). Date-only (`YYYY-MM-DD`) and compact offset without colon (`+0700`) are **not** accepted. |

**Field location:** `displayAt` is a **top-level** field on the item (same level as `source`). It is **not** inside `display`. The `display` object is for render preferences (scaling, loop, margin); `displayAt` is scheduling metadata.

**Timezone rules (normative):** Implementations that filter by `displayAt` **MUST** resolve wire values as follows:

| Format | Example | Behavior |
|:-------|:--------|:---------|
| With timezone (`Z`) | `2026-07-21T00:00:00Z` | Absolute — global sync |
| With offset | `2026-07-21T09:00:00+07:00` | Absolute — global sync |
| Without timezone | `2026-07-21T00:00:00` | Display-locale local time |

**Clock authority:** Timezone-less values **MUST** resolve in the **display locale** (§2) — the local timezone and clock of the display that presents the playlist — **not** the casting client or phone. Absolute (`Z` / offset) values **MUST** compare as the same UTC instant everywhere.

**DST gap and fold (bare local):** When resolving a timezone-less wall time in the display locale:

- **Gap** (spring-forward; local time does not exist): resolve to the **first valid local instant after** the gap.
- **Fold** (fall-back; local time occurs twice): resolve to the **earlier** of the two ambiguous instants.

Absolute `Z` / offset values are unaffected (they already name a unique instant).

**Current time (`now`):** In §3.5.3–§3.5.4, **`now`** means the current instant on the display-locale clock used for §3.5.2 resolution (same authority as bare-local `displayAt`).

**Publisher controls behavior:**

- Global release (same instant worldwide): include timezone (`Z` or offset)
- Local release (each display’s local time): omit timezone (local datetime with seconds)

**Example item:**

```json
{
  "title": "Study in Blue",
  "source": "https://example.com/art/blue.html",
  "displayAt": "2026-07-21T00:00:00Z",
  "note": { "text": "Curated by Casey Reas." },
  "display": {
    "scaling": "fit",
    "loop": true
  }
}
```

#### 3.5.3 Playback eligibility

When displayAt scheduling is active (§3.5.1), playback **MUST** include only eligible items from the current playlist item list. Eligibility is determined as follows:

1. **MUST** resolve each item’s `displayAt` to an **instant** using §3.5.2. Comparisons against `now` **MUST** use those instants — **not** lexical string comparison of the wire values.
2. Let *past* be items that have a resolvable `displayAt` whose instant ≤ now. If *past* is empty, the **current release** is empty; skip to step 4.
3. Otherwise let `max_instant` be the maximum resolved instant in *past*. Items whose resolved instant equals `max_instant` form the **current release** (same release even when wire strings differ, e.g. `2026-07-21T00:00:00Z` and `2026-07-21T07:00:00+07:00`).
4. **Eligible items** = current release items (possibly empty) **plus** every item with **no** `displayAt` (always eligible).
5. **MUST** preserve order among eligible items as they appear in the playlist item list.
6. Older archive and future items **MUST NOT** be played. They **MAY** remain visible in catalog UIs.

**Summary:** Play items from the most recent release that has happened + items with no time restriction.

**Example** (now = 2026-07-22 14:00 display-locale local):

```text
Playlist items (in order):
  [0] Intro      — no displayAt
  [1] Work A     — displayAt: 2026-07-21T00:00:00
  [2] Work B     — displayAt: 2026-07-22T00:00:00
  [3] Work C     — displayAt: 2026-07-22T00:00:00  (same instant as B)
  [4] Outro      — no displayAt
  [5] Work D     — displayAt: 2026-07-23T00:00:00
```

- Items with resolved instant ≤ now: A, B, C → `max_instant` = 2026-07-22T00:00:00
- Current release: B, C
- Always eligible: Intro, Outro
- **Playback includes (in order):** Intro, Work B, Work C, Outro
- **Excluded:** Work A (older), Work D (future)

#### 3.5.4 Playback transitions

When displayAt scheduling is active (§3.5.1), playback **MUST** update when eligibility changes:

1. Find `next_instant` = the minimum resolved `displayAt` instant where that instant > now (if any). Every item with a resolvable `displayAt` **MUST** be considered a timer candidate.
2. If `next_instant` exists, playback **MUST** transition at that time.
3. Playback **MUST** also re-evaluate eligibility when: resuming after sleep/restart, the display-locale clock or timezone changes materially (manual clock set, timezone switch, DST transition), or the playlist item list changes (document refresh, cast, enrichment that changes items, etc.).
4. If there is no future `displayAt` instant, no timer is needed. Eligibility remains stable until a step-3 trigger.

There is no polling and no midnight-specific logic. Scheduling is driven by the actual `displayAt` values.

**Immediate transition (normative):** When eligible items change (membership, order, or any item's `source`), the implementation **MUST** apply the new eligible set **immediately** — it **MUST NOT** wait for the current item's `duration` or `loop` cycle to finish. Which item becomes (or remains) the playhead **MUST** follow the cursor rules below. Crossing a `displayAt` threshold that yields a new **non-empty** `max_instant` **MUST** surface the new release's first item (rule 1); membership-only changes that leave the current item eligible **MUST NOT** restart playback when rule 2 applies.

**Item identity (normative):** For “same item” / continue decisions, identity **MUST** use the item’s `id` when present; otherwise `source`; otherwise the item’s index in the playlist item list.

**Unchanged eligibility skip (normative):** If eligibility has not changed (same ordered identities and the same `source` for each), the implementation **MAY** skip transition and **SHOULD** preserve in-progress playback. A refresh that changes `source` on the same identity **MUST** reload that item.

**Which item to play after eligibility changes (normative):** If no items are eligible, follow §3.5.5 (idle/blank or hold last frame). Otherwise:

1. If a **new release** becomes current — meaning `max_instant` changed to a **new non-empty** value (current release non-empty) — playback **MUST** begin at the **first current-release item in playlist order** — not at an always-eligible item that precedes it. Example: Daily midnight **MUST** start the new day's work, not restart a leading intro. If that item has a `note` (§3.4), show the intermission first. A change from a prior `max_instant` to **empty** (clock rollback; no current release) does **not** use this rule — continue at rule 2.
2. Else if the **current item is still eligible**, continue playing it. If its `source` changed (same identity, new URI), reload the new `source`.
3. Else if a **current release exists** (non-empty), begin at the first current-release item in playlist order.
4. Else begin at the **first eligible item** in playlist order.

**Start item:** When starting playback, select the item per the rules above. Starting always at index 0 is **not** sufficient when always-eligible items precede the current release (Daily midnight must start the new day's work, not a leading intro).

#### 3.5.5 Duration, loop, and edge cases

- `duration` and `loop` **MUST** apply **only among** currently eligible items.
- If every resolvable `displayAt` is still in the future, only items without `displayAt` are eligible.
- If no items are eligible, the implementation **MAY** show an idle or blank state, or **MAY** hold the last frame of the previous item.
- Multiple items with the same resolved `displayAt` instant **MUST** all be eligible together.
- An item whose `displayAt` is not an accepted §3.5.2 wire form, or cannot be resolved to an instant (invalid calendar/clock value), **MUST** be treated as **not eligible** and **MUST NOT** contribute a timer candidate.
- Implementations that do not understand `displayAt` scheduling **SHOULD** ignore `displayAt` and play the full list (degraded but functional).

#### 3.5.6 Independence from item sourcing

`displayAt` scheduling applies to the **current playlist item list**, regardless of how that list was obtained (static `items` in the playlist document, items produced by `dynamicQuery` (§4), or any combination).

- §4 defines how `dynamicQuery` builds or updates the item list.
- §3.5 defines how `displayAt` selects which of those items play, and when playback transitions.
- The two mechanisms are independent: an item list **MAY** contain items with or without `displayAt`. When displayAt scheduling is active (§3.5.1), §3.5.3–§3.5.5 apply uniformly to every item in the list.
- Whenever the item list changes, re-evaluate eligibility and timers per §3.5.3–§3.5.4.

#### 3.5.7 Example: Daily playlist

See also `extensions/playlists/examples/daily-by-display-at.json` (same item order and days as below).

```json
{
  "title": "Daily",
  "items": [
    {
      "title": "Evergreen Intro",
      "source": "https://cdn.example.com/intro.html"
    },
    {
      "title": "Day 1 Work",
      "source": "https://cdn.example.com/day1.html",
      "displayAt": "2026-07-21T00:00:00",
      "note": { "text": "Curated by Casey Reas." }
    },
    {
      "title": "Day 2 Work",
      "source": "https://cdn.example.com/day2.html",
      "displayAt": "2026-07-22T00:00:00",
      "note": { "text": "Exploring generative landscapes." }
    },
    {
      "title": "Day 3 Work",
      "source": "https://cdn.example.com/day3.html",
      "displayAt": "2026-07-23T00:00:00",
      "note": { "text": "A study in color and form." }
    }
  ]
}
```

**Behavior** (display-locale local time; no timezone on `displayAt`):

| Display-locale local time | Eligible items (playlist order) | Cursor after eligibility change |
|:--------------------------|:--------------------------------|:--------------------------------|
| 2026-07-20, 10:00 (pre-Day 1) | Evergreen Intro only | First eligible → Evergreen Intro |
| 2026-07-21, 00:00 (first entry into Day 1 release) | Evergreen Intro, Day 1 Work | New `max_instant` → Day 1 Work (not Intro) |
| 2026-07-21, 10:00 (same-day refresh; Day 1 already playing) | Evergreen Intro, Day 1 Work | `max_instant` unchanged → continue Day 1 if still present |
| 2026-07-22, 00:00 (timer fires → immediate transition) | Evergreen Intro, Day 2 Work | New `max_instant` → Day 2 Work (not Intro restart) |
| 2026-07-23, 00:00 (timer fires → immediate transition) | Evergreen Intro, Day 3 Work | New `max_instant` → Day 3 Work |
| 2026-07-24, 10:00 (post-Day 3; no future `displayAt`) | Evergreen Intro, Day 3 Work | `max_instant` unchanged → continue current item if still present |

### 3.6 Inline Manifest

The **`inlineManifest`** field carries a **DP-1 Ref Manifest document inline on a `PlaylistItem`**, as an alternative to hosting it behind `ref`. It introduces **no new schema**: the value is a complete Ref Manifest (see [ref-manifest.md](../../core/v1.2.0/ref-manifest.md)) and **MUST** validate against the same schema (`schemas/v1.2.0/ref-manifest.json`) as a remote manifest. One standardized document, two carriage options.

**Motivation:** Ref manifests carry the standardized metadata block (title, `artists[]`, `creditLine`, …) that players use for labeling and crediting. Playlists built locally (e.g. by `ff-cli`) have nowhere to host a `ref`, which in practice left their items without structured metadata. Inline carriage closes that gap without inventing a parallel metadata concept.

**Field:**

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `inlineManifest` | object (Ref Manifest) | OPTIONAL | A full Ref Manifest document, inline. Same schema and validation as a manifest fetched via `ref`. |

**Precedence:** When both `ref` and `inlineManifest` are present on an item, **`ref` overrides `inlineManifest`** — the remote manifest is authoritative and the inline copy serves as a fallback (e.g. for offline or degraded fetch). Within the core resolution order (ref-manifest.md §7) the inline manifest occupies the same slot as `ref`, immediately below it:

```
defaults → inlineManifest → ref → item.local
```

**Integrity:** A remote manifest served over mutable HTTPS requires `refHash`. An inline manifest needs no separate hash: its bytes are part of the playlist document and are therefore **covered by the DP-1 playlist signature** (core §7.1) directly.

**Validation:** Validators and SDKs **MUST** apply the unmodified Ref Manifest schema to `inlineManifest`. A playlist whose `inlineManifest` fails that schema is invalid in the same way a fetched manifest failing it would be. Emitters **MUST** populate the manifest envelope (`refVersion`, `id`, `created`, `locale`) exactly as they would for a hosted manifest.

**Player behavior:** Players that consume ref manifests **SHOULD** consume `inlineManifest` through the same code path, applying the precedence above. Players that ignore ref manifests **MAY** ignore `inlineManifest`; unknown-field tolerance in core DP-1 makes it invisible to them.

**Example (item with inline manifest):**

```json
{
  "title": "Pre-Process",
  "source": "https://example.com/art/pre-process.html",
  "duration": 240,
  "inlineManifest": {
    "refVersion": "0.1.0",
    "id": "ref-9d26ecb3",
    "created": "2026-07-28T00:00:00Z",
    "locale": "en",
    "metadata": {
      "title": "Pre-Process",
      "artists": [{ "name": "Casey Reas", "id": "" }]
    }
  }
}
```

---

### 3.7 Visibility

A playlist **MAY** carry an optional top-level `visibility` string. It says whether the playlist's owner wants it found through directories, or only by people who already have its address. The typical case is a playlist someone made and sent to a few people by link.

| Value | Meaning |
|:------|:--------|
| `public` | Directories **MAY** list the playlist. Same as omitting the field. |
| `unlisted` | Directories that implement this section **MUST** leave the playlist out of every listing. |

Excerpt (signatures omitted):

```json
{
  "dpVersion": "1.1.0",
  "id": "6f1c2b8e-4d3a-4f6e-9b1a-2c7d8e9f0a1b",
  "slug": "for-a-friend-6f1c2b8e",
  "title": "For a Friend",
  "created": "2026-10-28T00:00:00Z",
  "visibility": "unlisted",
  "items": [
    {
      "id": "0b5e8f2a-7c1d-4e3b-a9f6-5d2c8b1e4a70",
      "title": "Pre-Process",
      "source": "https://cdn.example.com/pre-process.html"
    }
  ]
}
```

**Rules:**

- **Signed intent.** `visibility` is part of the signed document (DP-1 §7.1), so only a signer can set it, and changing it is a re-signed replacement like any other edit. A feed **MUST NOT** add, drop or rewrite it.
- **Not access control.** An unlisted playlist is still served to anyone who requests its address, and anyone who has the address can pass it on. A directory built before this section may still list it, and a container that names it publishes its address (see **Containers**). An author who needs secrecy should not put the playlist on a public feed. Because the address is the main protection, producers **SHOULD** give unlisted playlists ids that cannot be guessed, such as a random (version 4) UUID.
- **Directories.** A directory **MUST** include a playlist only when `visibility` is absent or exactly `public`. Any other value, including one a later version defines, **MUST** be treated as `unlisted`: a directory that does not understand the request fails closed. Non-string values are invalid.
- **Containers.** A channel that references an unlisted playlist names it in the container's own signed document. Listing that container's members (for example a feed's playlist list filtered by channel) **MAY** therefore include the unlisted playlist: the container's author chose to name it.
- **Aliases.** A feed **SHOULD NOT** resolve an unlisted playlist through any alias that is easier to guess than its id, such as a `slug` derived from the title. It **MAY** still hold the alias for uniqueness.
- **Playback.** Visibility has no effect on playback. Players play an unlisted playlist exactly as they play a public one.

---

### 3.8 Satellites

A playlist **MAY** carry an optional top-level `satellites` array. Each entry names a smaller, independently signed playlist published around this one — a burn record, a set of mementos, a catalog or launch-party edition — that a consumer implementing this section **SHOULD** present as a labeled section of this playlist's page, rather than as a show of its own. The relation is named on the parent, the same pattern `Channel.playlists[]` already uses one level up: the satellite's own document carries no back-reference.

**`$defs/Satellite`:**

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `playlist` | string (URI) | **REQUIRED** | Absolute URI of the satellite's own playlist. Not a channel-relative or otherwise relative address: `format: uri` (JSON Schema) requires an absolute URI, and this section defines no relative-resolution rule. |
| `kind` | string | **REQUIRED** | Open vocabulary (as in content-rating): the kind of satellite this is, e.g. `"burn"`, `"mementos"`, `"catalog"`, `"launch-party"`. Any string is valid; an unrecognized value is still a valid satellite, just an unlabeled one. |
| `title` | string | OPTIONAL | Heading shown above the satellite's items (1–200 characters), when different from a human-readable form of `kind`. |
| `note` | string | OPTIONAL | One paragraph of context shown above the satellite's items (1–2000 characters), e.g. what a memento is and when it was given out. |

Excerpt (signatures omitted):

```json
{
  "dpVersion": "1.1.0",
  "id": "1b1f2b4e-6a3d-4c2e-9f0a-7d8e9f0a1b2c",
  "slug": "peer-to-peer-pjb",
  "title": "Peer to Peer",
  "satellites": [
    {
      "playlist": "https://feed.feralfile.com/playlists/peer-to-peer-launch-party-exclusive-wci",
      "kind": "launch-party",
      "title": "Launch Party Exclusive",
      "note": "One edition given to guests at the Peer to Peer launch event."
    }
  ],
  "items": [
    {
      "id": "d4e5f6a7-b8c9-4d0e-9f1a-2b3c4d5e6f70",
      "title": "Peer to Peer",
      "source": "https://example.com/art/peer-to-peer/index.html"
    }
  ]
}
```

A parent **MAY** name more than one satellite, with or without `title`:

```json
{
  "dpVersion": "1.1.0",
  "id": "2c3d4e5f-7b4e-4d3f-a05b-8e9f0a1b2c3d",
  "slug": "unsupervised",
  "title": "Unsupervised",
  "satellites": [
    { "playlist": "https://feed.feralfile.com/playlists/unsupervised-burn", "kind": "burn" },
    { "playlist": "https://feed.feralfile.com/playlists/unsupervised-mementos", "kind": "mementos", "title": "Mementos" }
  ],
  "items": [
    {
      "id": "3d4e5f6a-8c5f-4e4a-b16c-9f0a1b2c3d4e",
      "title": "Unsupervised",
      "source": "https://example.com/art/unsupervised/index.html"
    }
  ]
}
```

**Rules:**

- **Channel membership is unchanged.** A satellite's playlist stays exactly where a producer already puts it for playback: a member of `channel.playlists[]`, immediately after its parent, same as today. This field **MUST NOT** be read as removing or reordering that membership — a satellite's own per-show channel independently folds its series into the parent's own series list for a per-show cast, but a site-wide, sequential, catalog-wide playback walks `channel.playlists[]` in order and carries the satellite's content only because it remains a member there. Removing it from the channel would silently drop it from that playback, since the parent's own playlist item deliberately excludes the satellite's items and nothing else in the sequence carries them.
- **Self-contained.** `satellites[]` is the whole mechanism for this relation: a consumer that implements this section renders the named satellite as a labeled section (`kind`, `title`, `note`) of its parent's page. A consumer that does not implement this section has no defined fallback here — it is free to list the satellite's playlist on its own terms, same as any playlist it does not have special handling for. This section does not ask a producer to set anything else (such as `visibility`, §3.7) to get that behavior, and does not change what §3.7 itself means for a playlist that happens to also be a satellite.
- **Independent document.** A satellite's playlist remains a complete, independently valid, independently signable `Playlist` — its own series, id and signature. This section adds no required field to it.
- **Parent-only.** `satellites[]` is named only on the parent. A satellite's own playlist **MUST NOT** be expected to carry a back-reference to its parent; a consumer that needs the relation in the other direction derives it by resolving every playlist's `satellites[]`, the same way it would for `channel.playlists[]`.

---

### 3.9 Renditions

The optional item-level **`renditions`** array lists other renditions of the work that `source` presents: another encoding or another way of delivering it, such as an HLS stream of a video file. It exists because a producer may hold such a URI that a consumer cannot derive from `source`.

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `uri` | string (URI) | **REQUIRED** | Absolute URI of the rendition. |
| `mediaType` | string | **REQUIRED** | Media type of what `uri` serves (`type/subtype`, parameters allowed), e.g. `application/vnd.apple.mpegurl` for HLS. |

When present, the array has at least one entry, in the producer's order of preference.

- **`source` is still required and is the default.** A player that does not implement this section, or finds no rendition it can play, plays `source`.
- **Using one is optional.** A player **MAY** play a rendition whose `mediaType` it supports instead of `source`. If that rendition fails to load or play, it **SHOULD** fall back to `source`.
- **Same work only.** A producer **MUST NOT** list a different work, an excerpt, a preview or a still as a rendition.
- **Identity and metadata do not change.** The item's identity (§3.5), `provenance`, `license` and `duration` apply whichever URI plays.
- **Integrity.** The playlist signature covers the listed URIs, not the bytes they serve. `repro` describes `source` only, so a player **SHOULD** play `source` for an item that carries `repro`.

```json
{
  "title": "Tide Study",
  "source": "https://example.com/art/tide-study.mp4",
  "renditions": [
    {
      "uri": "https://stream.example.com/tide-study/manifest/video.m3u8",
      "mediaType": "application/vnd.apple.mpegurl"
    }
  ]
}
```

---

## 4 · Dynamic Query

The `dynamicQuery` extension enables playlists to fetch items dynamically from external indexers. It provides a **deterministic, machine-executable interface** for real-time content discovery.

### 4.1 Core Principles

**Machine-Executable Interface**  
Defines a rigid contract for request construction and response parsing, moving beyond opaque metadata.

**Fast Start, Rich Upgrade**  
Players **MUST** render static playlist items immediately and execute the `dynamicQuery` asynchronously to enrich the view. When displayAt scheduling is active (§3.5.1), playback of that item list still follows §3.5 (only eligible items play).

**Deterministic Resolution**  
Standardized template variables and protocol profiles ensure different players produce identical requests for the same user context.

### 4.2 Dynamic Query Schema

```json
"dynamicQuery": {
  "profile": "graphql-v1",
  "endpoint": "https://indexer.example.com/graphql",
  "method": "POST",
  "headers": {
    "Content-Type": "application/json"
  },
  "query": "query { userWorks(address: \"{{viewer_address}}\", chain: \"{{chain}}\", limit: {{limit}}) { id title source duration } }",
  "responseMapping": {
    "itemsPath": "data.userWorks",
    "itemSchema": "dp1/1.0"
  }
}
```

**Dynamic Query Fields:**

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `profile` | string | **REQUIRED** | Resolution profile with version: `"https-json-v1"`, `"graphql-v1"`. |
| `endpoint` | string (URI) | **REQUIRED** | Indexer service endpoint URL. |
| `method` | string | OPTIONAL | HTTP method (`"GET"`, `"POST"`). Default: `"POST"` for graphql-v1, `"GET"` for https-json-v1. |
| `headers` | object | OPTIONAL | HTTP headers to include in the request. |
| `query` | string | OPTIONAL | Query payload. For `graphql-v1`: GraphQL query string. For `https-json-v1`: URL query parameters (GET) or request body template (POST). |
| `responseMapping` | object | **REQUIRED** | Instructions for parsing the response. See §4.6. |

### 4.3 Resolution Profiles (v1)

The `v1` suffix defines the versioned interface contract for reliability and long-term hardware support.

#### 4.3.1 `https-json-v1`

REST-style profile supporting standard HTTP methods with JSON payloads.

**Request format:**
- Method: `GET` or `POST`
- Headers: Custom headers from `headers` field
- Query string (GET): The `dynamicQuery` executor hydrates `{{...}}` templates in `query` field, then appends to endpoint URL
- Body (POST): The `dynamicQuery` executor hydrates `{{...}}` templates in `query` field, then parses as JSON body

**Response format:**
- JSON object
- Items extracted via `responseMapping.itemsPath`

**Example (GET with query parameters):**
```json
"dynamicQuery": {
  "profile": "https-json-v1",
  "endpoint": "https://api.example.com/artworks",
  "method": "GET",
  "query": "chain=ethereum&owner={{viewer_address}}&limit=20",
  "responseMapping": {
    "itemsPath": "artworks",
    "itemSchema": "dp1/1.0"
  }
}
```

**Hydration example:**
- Before: `"query": "chain=ethereum&owner={{viewer_address}}&limit=20"`
- After: `GET https://api.example.com/artworks?chain=ethereum&owner=0xabc123...&limit=20`

**Example (POST with JSON body):**
```json
"dynamicQuery": {
  "profile": "https-json-v1",
  "endpoint": "https://api.example.com/artworks/query",
  "method": "POST",
  "headers": {
    "Content-Type": "application/json"
  },
  "query": "{\"filter\": {\"owner\": \"{{viewer_address}}\", \"chain\": \"ethereum\"}}",
  "responseMapping": {
    "itemsPath": "data.artworks",
    "itemSchema": "dp1/1.0"
  }
}
```

**Hydration example:**
- Before: `"query": "{\"filter\": {\"owner\": \"{{viewer_address}}\", \"chain\": \"ethereum\"}}"`
- After: Request body `{"filter": {"owner": "0xabc123...", "chain": "ethereum"}}`

#### 4.3.2 `graphql-v1`

Profile for executing GraphQL queries with versioned schema.

**Request format:**
- Method: `POST`
- Headers: `Content-Type: application/json`
- The `dynamicQuery` executor hydrates `{{...}}` templates in `query` field
- Body: GraphQL query sent in standard envelope format

**Response format:**
- Standard GraphQL response envelope:
  ```json
  {
    "data": { ... },
    "errors": [ ... ]
  }
  ```

**Example:**
```json
"dynamicQuery": {
  "profile": "graphql-v1",
  "endpoint": "https://indexer.example.com/graphql",
  "query": "query { ownedWorks(address: \"{{viewer_address}}\") { id title source } }",
  "responseMapping": {
    "itemsPath": "data.ownedWorks",
    "itemSchema": "dp1/1.0"
  }
}
```

**Hydration example:**
- Before: `"query": "query { ownedWorks(address: \"{{viewer_address}}\") { id title source } }"`
- After: Request body `{"query": "query { ownedWorks(address: \"0xabc123...\") { id title source } }"}`

### 4.4 Template Variable Hydration

The component that executes `dynamicQuery` **MUST** hydrate template placeholders directly in the `query` string before execution.

**Standard Template Variables:**

| Variable | Type | Description | Example |
|:---------|:-----|:------------|:--------|
| `{{viewer_address}}` | string | Active wallet address of the user. | `"tz1..."` or `"0x..."` |
| `{{chain}}` | string | Target blockchain. | `"ethereum"`, `"tezos"`, `"bitmark"` |
| `{{limit}}` | integer | Maximum number of items to return. | `20`, `50` |
| `{{series_id}}` | integer | Series or collection identifier. | `42`, `777` |

**Hydration rules:**
- Template variables use double curly braces: `{{variable_name}}`
- The `dynamicQuery` executor **MUST** replace all `{{...}}` templates in the `query` field before sending the request
- If a template cannot be resolved, the executor **MUST** fail gracefully (skip query; show static content)
- If no `{{...}}` templates are present in query, it is used as-is (static query)
- Custom variables beyond the standard set are **NOT** supported in v0.2.0

**Example hydration (GraphQL):**

Before:
```json
"query": "query { works(address: \"{{viewer_address}}\", limit: {{limit}}) { id title } }"
```

After (with user wallet connected):
```json
"query": "query { works(address: \"0xabc123...\", limit: 20) { id title } }"
```

**Example hydration (REST):**

Before:
```json
"query": "owner={{viewer_address}}&chain={{chain}}"
```

After (with user wallet connected):
```json
"query": "owner=0xabc123...&chain=ethereum"
```

### 4.5 Response Mapping

The `responseMapping` object defines how to extract playlist items from the indexer response.

**Response Mapping Fields:**

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `itemsPath` | string | **REQUIRED** | JSON path to the array of items (dot notation). |
| `itemSchema` | string | **REQUIRED** | Schema identifier referencing DP-1 version: `"dp1/1.0"`, `"dp1/1.1"`, etc. |
| `itemMap` | object | OPTIONAL | Field mapping from response to DP-1 item schema. See §4.5.1. |

**Example:**
```json
"responseMapping": {
  "itemsPath": "data.userWorks",
  "itemSchema": "dp1/1.0"
}
```

#### 4.5.1 Item Schema Validation

Response items **MUST** conform to the DP-1 PlaylistItem schema specified by the `itemSchema` version reference.

**Supported schema versions:**
- `"dp1/1.0"`: PlaylistItem schema from DP-1 v1.0.x (§3.2)
- `"dp1/1.1"`: PlaylistItem schema from DP-1 v1.1.x (§3.2)

**Minimum required fields in response:**
- `id` (UUID)
- `title` (string)
- `source` (URI)

**Optional fields:**
- `duration` (number)
- `license` (string)
- `display` (object)
- `provenance` (object)
- `note` (object; experimental intermission per §3.4)
- `displayAt` (string; ISO 8601 scheduling datetime per §3.5) — optional on mapped items
- `inlineManifest` (object; a full Ref Manifest carried inline per §3.6, validated by the unmodified Ref Manifest schema)
- `renditions` (array; alternative renditions per §3.9)
- All other PlaylistItem fields per DP-1 §3.2

**Validation path:** Core `itemSchema` versions define base PlaylistItem fields. When the playlists extension is in use, items **MUST** be validated against core PlaylistItem composed with the extension item overlay (`note`, `displayAt`, `inlineManifest`, `renditions`) — the same overlay used for static items in `playlist_with_extension.json` / `playlist_item_with_extension.json`. Both composed schemas reference a single definition of that overlay (`schema.json#/$defs/PlaylistItemExtension`), so the whole-playlist and single-item paths enforce identical per-item constraints. This applies to items in the signed playlist document and to items accepted from `dynamicQuery` before they enter the playlist item list. How `displayAt` affects playback after acceptance is defined only in §3.5 (independent of item sourcing).

**Field mapping (optional):**

If the indexer returns different field names, use `itemMap`:

```json
"responseMapping": {
  "itemsPath": "artworks",
  "itemSchema": "dp1/1.0",
  "itemMap": {
    "id": "artwork_id",
    "title": "name",
    "source": "media_url"
  }
}
```

The `dynamicQuery` executor **MUST** transform response items using the mapping before validating against the specified DP-1 schema version.

### 4.6 Player Implementation Requirements

#### 4.6.1 Rendering Strategy

**Fast start:**
1. Players **MUST** render static playlist items immediately (target <2s)
2. Players **MUST** execute `dynamicQuery` asynchronously (non-blocking)
3. Players **MUST** continue showing static content until dynamic items are ready

When displayAt scheduling is active (§3.5.1), the items that play from that list **MUST** still follow §3.5 (eligibility and transitions). Assembling the item list via `dynamicQuery` remains as above.

**Dynamic enrichment:**
1. Validate response structure and item schema against specified DP-1 version
2. Transform items using `itemMap` (if present)
3. Merge or append dynamic items to playlist (implementation-defined)
4. Update display without disrupting current playback

#### 4.6.2 Error Handling

Players **MUST** handle failures gracefully:

| Error Condition | Required Behavior |
|:----------------|:------------------|
| Network failure | Continue playing static content, retry with exponential backoff (optional). |
| Invalid response | Log error, continue with static content, do not crash. |
| Missing template placeholder | Skip query execution, show static content. |
| Signature verification failed | Reject entire playlist per DP-1 §7.1. |
| Schema validation failed | Log error, discard invalid items, show valid items only. |

**Players MUST ensure the screen never goes dark due to dynamic query failures.**

#### 4.6.3 Caching & Rate Limiting

**Recommendations:**
- Cache dynamic query results for reasonable TTL (e.g., 5-15 minutes)
- Respect HTTP cache headers from indexer responses
- Implement rate limiting to prevent excessive API calls
- Use request deduplication for concurrent queries

### 4.7 Security & Trust

#### 4.7.1 Signed Intent

The entire `dynamicQuery` block **MUST** be:
- Part of the JCS canonical form (RFC 8785)
- Covered by the DP-1 playlist signature (§7.1)
- Verified before execution

This prevents request-tampering and ensures curator intent is preserved.

#### 4.7.2 Rights-Awareness

Players **MUST** verify `license` fields before executing queries that result in public display:

- Check license mode (`open`, `token`, `subscription`) per DP-1 §7.2
- Verify wallet ownership or subscription status before displaying restricted content
- Apply license restrictions to dynamically-fetched items

#### 4.7.3 Privacy & Data Minimization

- Players **SHOULD** only send necessary data to indexers
- Indexer endpoints **SHOULD** use HTTPS
- Players **MAY** implement allowlists for trusted indexer domains
- Players **SHOULD** provide transparency about data sharing

---

## 5 · Signatures

Playlists with extensions **MUST** be signed per DP-1 §7.1.

**Signature coverage:**
- Playlist signature covers the **entire playlist object** including all extension fields
- The `dynamicQuery` block is part of the signed payload
- Item-level `displayAt` values present in the signed playlist document are part of the signed payload
- Signature verification **MUST** occur before executing dynamic queries
- Items returned by `dynamicQuery` are not part of that signed document; their acceptance is governed by §4. Playback scheduling for any accepted item that carries `displayAt` is governed by §3.5.

**Canonical form:**
- JSON Canonicalization Scheme (JCS, RFC 8785)
- UTF-8 encoding (no BOM)
- LF line terminators
- Excludes `signature` and `signatures` fields

---

## 6 · Indexer Integration

### 6.1 For Indexer Providers

Indexers implementing DP-1 Playlist dynamic query support should:

**Protocol Support:**
- Implement one or more resolution profiles: `https-json-v1`, `graphql-v1`
- Follow standard protocol conventions (GraphQL spec, REST best practices)
- Return structured JSON responses matching declared schema

**Response Format:**
- For `graphql-v1`: Use standard `{"data": {...}, "errors": [...]}` envelope
- For `https-json-v1`: Return JSON object with items at declared `itemsPath`
- Ensure response items conform to specified DP-1 schema version (e.g., `dp1/1.0`)

**Documentation:**
- Document supported query parameters and template placeholders
- Provide example queries and responses
- Publish schema documentation (GraphQL schema, OpenAPI spec)
- Maintain changelog for API versioning

### 6.2 Example GraphQL Schema

```graphql
type Query {
  userWorks(
    address: String!
    chain: String!
    limit: Int
  ): [Artwork!]!
  
  seriesWorks(
    seriesId: Int!
  ): [Artwork!]!
}

type Artwork {
  id: ID!
  title: String!
  source: String!
  duration: Int
  provenance: ProvenanceBlock
}

type ProvenanceBlock {
  contract: ContractInfo!
}

type ContractInfo {
  chain: String!
  chainId: String   # CAIP-2, e.g. "eip155:8453"; see core §6
  standard: String
  address: String
  seriesId: Int
  tokenId: String
  uri: String
}
```

---

## 7 · Compliance & Testing

### 7.1 Extension Badge: "DP-1 Playlist v0.2"

**Requirements:**
- Parse all extended playlist fields (catalog UIs **MAY** display them)
- Verify playlist signatures per DP-1 §7.1 on the full catalog document before eligibility filtering when displayAt scheduling is active (§3.5.1)
- Handle missing optional fields gracefully
- Feeds and other directories **MUST** apply §3.7 to every listing they serve
- Any implementation that accepts playlists with item-level `displayAt` for scheduled playback **MUST** implement eligibility, transitions, and start-item selection per §3.5. Catalog-only clients that never perform playback **MAY** omit filtering and **MUST NOT** claim scheduled-playback compliance.
- Pass reference test suite (10+ sample playlists)

### 7.2 Optional Badge: "DP-1 Playlist Dynamic"

**Requirements:**
- Full playlist extension badge requirements
- Implement at least one resolution profile (`https-json-v1` or `graphql-v1`)
- Support template placeholder hydration per §4.4
- Implement response mapping and schema validation per §4.5
- Handle errors gracefully per §4.6.2
- Obtain user consent before sharing wallet addresses
- Pass dynamic enrichment test scenarios

### 7.3 Test Suite

**Test scenarios:**
- Extended metadata (curators, summary, coverImage)
- Dynamic query with `graphql-v1` profile (success case)
- Dynamic query with `https-json-v1` profile (success case)
- Template placeholder hydration
- Response mapping and schema validation
- Indexer failure handling (network error, invalid response)
- User consent workflow for wallet address sharing
- Signature verification including `dynamicQuery` block
- Signature verification of full catalog (`displayAt` on document items, archive/future items) **before** eligibility filter when displayAt scheduling is active (§3.5.1)
- displayAt scheduling active: eligible = current release (latest past `max_instant`) + items with no `displayAt` (order preserved)
- No items with `displayAt`: play full list; ignore `displayAt` for filtering
- `displayAt` timezone forms: bare local vs `Z` / offset absolute equality; date-only and compact offset rejected; DST gap/fold rules for bare local
- Invalid `displayAt` not eligible and not a timer candidate
- Threshold: immediate transition; does not wait for `duration`/`loop`
- Unchanged eligibility skip: same identity sequence **and** same `source` per item; `source` change on same identity forces reload
- Cursor rule 1: new **non-empty** `max_instant` → start at first current-release item (not leading always-eligible); empty release after rollback falls through to rules 2–4
- Cursor rule 2: current item still eligible → continue; reload if `source` changed
- Cursor rule 3: current item left eligibility but a current release exists → start at first current-release item
- Cursor rule 4: otherwise → first eligible item
- Display-locale clock/timezone change triggers re-evaluation (§3.5.4 step 3)
- Multiple items same `displayAt` instant in the current release (§3.5.3 example B+C)
- No eligible items: idle/blank or hold last frame (§3.5.5)
- Future-only `displayAt`: only items without `displayAt` are eligible
- Item list change (refresh / enrichment) triggers re-evaluation per §3.5.6
- Independence: `displayAt` rules apply the same whether items came from static `items` or `dynamicQuery` (§3.5.6)
- Favorites / non-scheduled copy: strip `displayAt` so past items remain playable

---


## 8 · Versioning & Future Extensions

### 8.1 Semantic Versioning

Playlist extension follows SemVer:
- **Major:** Breaking changes to schema or behavior
- **Minor:** Additive features, backward-compatible
- **Patch:** Bug fixes, clarifications, editorial changes

Current version: **0.2.0**

**Draft amendments.** While the extension is a draft, an optional field that adds no required player behavior may be added as a dated amendment, without a version bump or `$id` change, and is recorded in the changelog (§11). Note, Inline Manifest and Visibility were added this way. A field that changes what conforming players must do (as displayAt scheduling did) takes a minor bump.

### 8.2 Proposed Future Features

**Potential v0.3.0 additions:**
- Additional template placeholders
- Support for additional resolution profiles (e.g., `grpc-v1`)
- Enhanced analytics/tracking fields

**Potential v1.0.0 changes:**
- Production-ready status after community feedback
- Finalized compliance badge requirements
- Reference implementation validation

---

## 9 · Governance

### 9.1 Extension Stewardship

- **Maintained by:** Feral File (2025-2026)
- **Community input:** GitHub discussions and pull requests
- **Versioning:** Aligned with DP-1 core release cycle

### 9.2 Proposing Changes

1. Open GitHub issue with proposal
2. Community discussion (minimum 2 weeks)
3. Reference implementation (for breaking changes)
4. Steering committee review (if applicable)
5. Version bump and publication

---

## 10 · References

- **DP-1 Core Specification:** `/docs/spec.md`
- **DP-1 Channel Extension:** `/docs/extension/channel.md`
- **DID Core Specification:** https://www.w3.org/TR/did-core/
- **RFC 8785 (JCS):** https://www.rfc-editor.org/rfc/rfc8785
- **JSON Schema Draft 2020-12:** https://json-schema.org/

---

## 11 · Changelog

### Amendment (2026-12-15) — Entity identity

- Core **Entity** `ref` now requires `id` (a UUID) instead of `key`; `key` is only the key whose signature on a Profile counts as the subject's own; new optional `slug` (Ref Manifest refVersion 1.5.0; core [profile.md](../../core/v1.2.0/profile.md)). Fixture `examples/items/rejected/entity-ref-without-key.json` is renamed `entity-ref-without-id.json`.

### Amendment (2026-12-10) — Entity ref

- The core **Entity** (§3.3) gains optional **`ref`**, the URI of a signed profile of a curator, partner or note author (Ref Manifest refVersion 1.4.0; core [profile.md](../../core/v1.2.0/profile.md), draft).
- Additive, following the §8.1 draft amendment rule: no required player behavior. A player that ignores `ref` shows the inline fields. A `ref` member on an entity that is not a string, or without `key` (`id` since 2026-12-15), previously unchecked, is now invalid.
- JSON: core v1.2.0 `schemas/ref-manifest.json` (`$defs/Entity`), reached through this extension's `$ref`; no extension schema or bundle changes. Examples: `examples/items/item-with-entity-ref.json`, `examples/items/rejected/entity-ref-not-string.json`, `examples/items/rejected/entity-ref-without-id.json`.
- No `$id` changed, and the extension remains **v0.2.0** (draft).

### Amendment (2026-12-09) — composed with core v1.2.0

- The composed schemas now build on DP-1 core **v1.2.0**: `playlist_with_extension.json` composes the new `bundles/playlist-core-v1.2.0.json`, `playlist_item_with_extension.json` references `schemas/v1.2.0/playlist.json#/$defs/PlaylistItem`, and `schema.json` references the Ref Manifest (`$defs/Entity`, `$defs/Link`, the `inlineManifest` document) at `schemas/v1.2.0/ref-manifest.json`, whose content is that of v1.1.0.
- What changes for documents: `provenance.contract` and `provenance.dependencies[]` accept `chainId`, checked for CAIP-2 shape and agreement with `chain` (core §6 "Network"). Nothing else. Additive: every document valid before this amendment stays valid.
- An indexer answering a `dynamicQuery` **SHOULD** return `chainId` on each item's contract; §4 and §6.2 examples select it. A player **MUST NOT** fill in a network the response does not state (core §6).
- `bundles/playlist-core-v1.1.0.json` is kept, frozen with the core release it mirrors, and no longer referenced.
- Examples: `examples/items/item-on-arbitrum-with-chain-id.json`, `item-on-tezos-with-chain-id.json`, `item-other-chain-with-chain-id.json`, `item-on-bitmark-without-chain-id.json` and `item-legacy-evm-without-chain-id.json` (still valid); ten single-constraint fixtures under `examples/items/rejected/` (`chain-id-*`, `dependency-chain-id-*`). Existing `evm` examples gained `chainId`.
- No `$id` of this extension changed, and it remains **v0.2.0** (draft).

### Amendment (2026-12-01) — renditions

- Documented optional item-level **`renditions`** (§3.9): an array of `$defs/Rendition` (`uri` and `mediaType`, both required), other encodings or deliveries of the same work, HLS included. `source` is unchanged and stays the default.
- Additive, following the §8.1 draft amendment rule: no required player behavior. A player that ignores the field plays `source`. A document without a `renditions` member validates as before; a `renditions` member of any other shape, previously unchecked, is now invalid.
- JSON: `extensions/playlists/schema.json` (`$defs/Rendition`, `PlaylistItemExtension.renditions`), which both composed schemas reference. Canonical core `playlist.json` is unchanged. Examples: `examples/items/item-with-renditions.json` and three single-field mutations under `examples/items/rejected/`.
- No `$id` changed, and the extension remains **v0.2.0** (draft).

### Amendment (2026-11-30) — Entity alias

- The core **Entity** (§3.3) gains optional **`alias`**, the name a curator, partner or note author goes by; `name` is their full name (Ref Manifest §4.2; added in place to core v1.2.0, no new refVersion). Consumers SHOULD display `alias` when present, else `name`.
- A consumer built before this displays `name`. A producer SHOULD publish a full name that differs from the display name only with consent.
- Additive, following the §8.1 draft amendment rule: no required player behavior. A document without an `alias` member validates and displays as before; an `alias` member that is not a non-empty string, previously unchecked, is now invalid.
- JSON: core v1.2.0 `schemas/ref-manifest.json` (`$defs/Entity`), reached through this extension's `$ref`; no extension schema or bundle changes. Examples: `examples/items/item-with-entity-alias.json`, `examples/items/rejected/entity-alias-empty.json`.
- No `$id` changed, and the extension remains **v0.2.0** (draft).

### Amendment (2026-11-09) — satellites

- Documented optional playlist-level **`satellites`** (§3.8): an array of `$defs/Satellite` (`playlist` URI and `kind`, both required; optional `title`, `note`) naming smaller playlists published around this one — a burn record, a memento run, a catalog or launch-party edition — so a consumer that implements this section renders each as a labeled section of this playlist's page instead of as a show of its own.
- Named on the parent only, the same pattern `Channel.playlists[]` already uses one level up: the satellite's own playlist carries no back-reference and needs no mandatory parent at mint time.
- Does **not** touch `channel.playlists[]` membership or ordering: a satellite's playlist stays exactly where a producer already puts it for playback, immediately after its parent, unchanged by this amendment.
- Self-contained: `satellites[]` carries the whole relation on its own. A consumer that implements §3.8 renders the named satellite as a section of its parent; this amendment defines no required interaction with `visibility` (§3.7) or any other field for that behavior.
- Additive, following the Note, Inline Manifest and Visibility precedent (see §8.1): a document without `satellites` validates exactly as before; no existing field's meaning changes.
- JSON: `extensions/playlists/schema.json` (top-level `satellites`, `$defs/Satellite`). Examples added: `extensions/playlists/examples/playlist-with-satellites.json`.
- No `$id` changed, and the extension remains **v0.2.0** (draft).

### Editorial (2026-10-30)

- §3.7 **Containers** names channels only. It also named playlist-groups, which DP-1 core removed (core §16, 2026-07-31).

### Amendment (2026-10-29) — Entity, links, note title and author, openAt

- `$defs/Entity` now references the **Entity** model defined once in the core Ref Manifest schema (`schemas/ref-manifest.json`, `$defs/Entity`), so a curator, partner or note author carries the same fields as `metadata.artists[]`: optional `role`, `location`, `addresses`, `avatar`, `biographies` and `links`, with `url` deprecated in favour of a `links` entry. The channels extension references the same definition, so the two cannot drift.
- `key` is no longer required on a curator. It is informational only, and a partner organization that has no DID is named by `name` and `links` instead of a placeholder.
- Documented optional playlist-level **`links[]`** (§3.3.1): editorial content about the playlist — articles, events, news — in the order to show it. References only; the content stays at the URL. Each entry is the core `$defs/Link`, which gains `profile`, `publication`, `article`, `event` and `news` types and optional `title`, `date`, `thumbnail` and `authors`, so a consumer draws a card from the entry alone without fetching the page behind it.
- Documented optional playlist-level **`openAt`** (§3.4): when the playlist's own subject became public, such as an exhibition's opening. It reuses `$defs/DisplayAt`'s wire shape for one date format, but it is **not** part of §3.5 displayAt Scheduling: it sets no eligibility, starts no timer and causes no activation. It is distinct from `created`, which is the document's issuance time and churns on re-export.
- `note` gains optional **`title`** (1–200 characters) and **`author`** (an Entity). Omitting `author` means the note is the curators' own.
- Additive for documents, following the Note, Inline Manifest and Visibility precedent (see §8.1): every playlist valid before this amendment stays valid, and none of the new fields asks a conforming player to do anything it did not do before. Two costs land on consumers rather than producers. A validator built on the previous shape rejects a playlist that uses a keyless curator or a new `Link.type` — the price of the loosening. And `schema.json` has referenced the core Ref Manifest since v0.2.0, but now does so for `Entity` and `Link` as well, so a validator must resolve `https://dp1.feralfile.com/schemas/v1.2.0/ref-manifest.json` to compile it.
- JSON: `extensions/playlists/schema.json` (`openAt`, `links`, `note.title`, `note.author`, `$defs/Entity`) and `extensions/playlists/bundles/playlist-core-v1.1.0.json` (mirrors the core edits). Examples: `examples/exhibition-with-curators-note-and-links.json`, `examples/items/item-with-entity-links-and-permissions.json`, `examples/items/item-with-medium.json`, and eight single-field mutations under `examples/items/rejected/`.
- No `$id` changed, and the extension remains **v0.2.0** (draft).

### Amendment (2026-10-28) — visibility

- Documented optional playlist-level **`visibility`** (§3.7): `public` (the default when absent) or `unlisted`. Directories that implement §3.7 leave an unlisted playlist out of every listing; it stays reachable by its address. It is a listing request inside the signed bytes, not access control: a directory built before this amendment may still list it.
- Directories fail closed: they list a playlist only when `visibility` is absent or exactly `public`, so a value they do not recognize keeps the playlist out. Container listings (a channel's or group's members) may include an unlisted playlist the container names. Feeds should not resolve an unlisted playlist by a guessable alias such as its slug.
- The schema accepts any string, following the content-rating extension's open vocabulary, so a value defined later cannot make an older validator refuse the whole document.
- JSON: `extensions/playlists/schema.json` (top-level `visibility`); example: `extensions/playlists/examples/unlisted-playlist.json`. Canonical core `playlist.json` is unchanged.
- Additive, following the Note and Inline Manifest precedent (see §8.1): a document without `visibility`, or with a string `visibility`, validates exactly as before. A non-string `visibility`, which the previous schema did not check, is now invalid. No `$id` changed, and the extension remains **v0.2.0** (draft).

### Amendment (2026-08-13) — single-item schema covers inlineManifest

- Fixed: `playlist_item_with_extension.json` hand-copied the per-item overlay and listed only `note` and `displayAt`, so validating a **single item** silently ignored `inlineManifest` while validating a **whole playlist** checked it. That contradicted §3.6, which requires validators to apply the unmodified Ref Manifest schema to `inlineManifest`, on exactly the path §4.5.1 mandates for `dynamicQuery` items.
- The overlay is now defined once as `schema.json#/$defs/PlaylistItemExtension` and referenced from both composed schemas (`playlist_with_extension.json` through the fragment's `items`, `playlist_item_with_extension.json` directly), so the two validation paths cannot drift apart again. `$ref` targets a `$defs` entry rather than `#/properties/items/items`, which would silently retarget if `items` ever changed shape.
- §4.5.1 corrected: the optional-fields list and the **Validation path** paragraph now both name `inlineManifest` alongside `note` and `displayAt`.
- Loosening-plus-editorial: no document that validates today stops validating. A single item carrying a malformed `inlineManifest` — which passed before — is now correctly rejected.
- No `$id` changed; the extension remains **v0.2.0** (draft).

### v0.2.0 (2026-07-21) — displayAt scheduling

- Bumped Playlist Extension from **0.1.0** to **0.2.0** (minor: additive `displayAt` per §8.1).
- Documented item-level **`displayAt`** (ISO 8601 subset: local datetime with seconds, or RFC 3339 `date-time` with bounded offset; date-only not accepted). displayAt scheduling activates automatically whenever the current item list contains at least one item with `displayAt`.
- Normative behavior: when displayAt scheduling is active, playback includes only eligible items (most recent release ≤ now + items with no `displayAt`).
- When displayAt scheduling is active, implementations **MUST** resolve each `displayAt` to an instant (§3.5.2; bare local = **display locale**, with DST gap/fold rules), preserve order, and transition immediately on threshold (does not wait for `duration`/`loop`).
- Which item to play: new release → first release item; else continue current if still eligible (reload if `source` changed); else first current-release item; else first eligible. No eligible items → idle/blank or hold last frame.
- Favorites / non-scheduled copies: **SHOULD** strip `displayAt`.
- Unchanged eligibility skip: same identity sequence (`id` / else `source` / else index) **and** same `source` per item.
- Re-evaluate also on material display-locale clock or timezone changes.
- Signatures verify the full catalog before filtering; the eligible playback subset is not separately signed.
- Composition with `dynamicQuery`: independent — §4 builds the item list; §3.5 applies `displayAt` uniformly to that list (§3.5.6).
- Offset wire form: colon required; hours `00–23`, minutes `00–59`; compact `+0700` rejected.
- §7.1 badge: scheduled playback with item-level `displayAt` **MUST** implement §3.5; catalog-only clients may omit without claiming scheduled-playback compliance.
- `DisplayAt` schema `oneOf`: local datetime / absolute `date-time` (mutually exclusive patterns; date-only rejected).
- JSON: `extensions/playlists/schema.json`; example: `extensions/playlists/examples/daily-by-display-at.json`. Canonical core playlist schema unchanged.
- Published resource URLs now use `/extensions/playlists/v0.2.0/`.

### Amendment (2026-04-13) — Note (experimental)

- Documented optional **`note`** on the playlist and on each **`PlaylistItem`**: `text` (required, ≤500 characters), `duration` (optional, default 20 seconds when omitted).
- Normative intent: players show a **dedicated intermission page** before the playlist starts or before an item, for the effective duration; **experimental** and **may be deprecated** in a later version.
- JSON: `extensions/playlists/schema.json` (playlist-level `note` and per-item `note` via `items` overlay; composed with the bundle using `allOf`). Canonical `core/v1.1.0/schemas/playlist.json` is unchanged.

### v0.1.0 (2026-03-11)

**Initial draft release of Playlist Extension.**

**Extended Playlist Fields:**
- `curators` (array of entity objects with verifiable identities)
- `summary` (playlist description, 1-2000 characters)
- `coverImage` (URI for playlist cover image)
- `dynamicQuery` (optional machine-executable indexer integration)

**Dynamic Query Features:**
- Machine-executable interface for indexer integration
- Resolution profiles: `https-json-v1`, `graphql-v1`
- Template placeholder hydration system (`{{viewer_address}}`, `{{chain}}`, `{{limit}}`)
- Response mapping with schema validation (`dp1/1.0`, `dp1/1.1`)
- Fast start, rich upgrade rendering strategy (target <2s static, async enrichment)
- Security: Signed intent, rights-awareness, user consent workflow
- Graceful fallback on failures (screen never goes dark)

**Entity Format:**
- One Entity model for curators, partners, publishers, note authors and artists, defined in the core Ref Manifest (refVersion 1.5.0): `name` (required); `alias`, `key`, `role`, `location`, `avatar`, `biographies`, `links` (optional)
- DID-based identities when the entity has one; `key` is informational only

**Player Requirements:**
- Immediate rendering of static content
- Asynchronous dynamic query execution
- User consent before sharing wallet addresses
- Graceful error handling with fallback to static content

**Indexer Integration:**
- Standard response formats (GraphQL envelope, REST JSON)
- Schema validation against DP-1 versions
- Rate limiting and caching recommendations

**Compliance:**
- Extension badge: "DP-1 Playlist v0.1"
- Optional badge: "DP-1 Playlist Dynamic"
- Test suite with 8+ scenarios

---

## Appendix A · JSON Schema

Canonical machine-readable schema: `extensions/playlists/schema.json`. The fragment below mirrors the shipped `$id` and the `displayAt` defs; prefer the file on disk when validating.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://dp1.feralfile.com/extensions/playlists/v0.2.0/schema.json",
  "title": "DP-1 Playlist Extension",
  "description": "Extended fields for DP-1 playlists",
  "type": "object",
  "properties": {
    "note": {
      "$ref": "#/$defs/Note"
    },
    "items": {
      "type": "array",
      "description": "Per-item extension fields. Composed with the core playlist schema via allOf: each element must still satisfy PlaylistItem from the bundle, and may include optional note and displayAt.",
      "items": {
        "type": "object",
        "properties": {
          "note": {
            "$ref": "#/$defs/Note"
          },
          "displayAt": {
            "$ref": "#/$defs/DisplayAt"
          }
        }
      }
    },
    "curators": {
      "type": "array",
      "items": {
        "$ref": "https://dp1.feralfile.com/schemas/v1.2.0/ref-manifest.json#/$defs/Entity"
      }
    },
    "links": {
      "type": "array",
      "items": {
        "$ref": "https://dp1.feralfile.com/schemas/v1.2.0/ref-manifest.json#/$defs/Link"
      }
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
    "visibility": {
      "type": "string",
      "description": "Whether directories may list the playlist (§3.7). Values defined: public (default when absent), unlisted. Directories treat any other value as unlisted."
    },
    "satellites": {
      "type": "array",
      "description": "Smaller playlists published around this one, rendered as sections of this playlist's page (§3.8). Does not affect channel.playlists[] membership or ordering.",
      "items": {
        "$ref": "#/$defs/Satellite"
      }
    },
    "dynamicQuery": {
      "type": "object",
      "required": ["profile", "endpoint", "responseMapping"],
      "properties": {
        "profile": {
          "type": "string",
          "enum": ["https-json-v1", "graphql-v1"]
        },
        "endpoint": {
          "type": "string",
          "format": "uri"
        },
        "method": {
          "type": "string",
          "enum": ["GET", "POST"]
        },
        "headers": {
          "type": "object"
        },
        "query": {
          "type": "string",
          "description": "Query string with optional {{...}} template placeholders"
        },
        "responseMapping": {
          "type": "object",
          "required": ["itemsPath", "itemSchema"],
          "properties": {
            "itemsPath": {
              "type": "string"
            },
            "itemSchema": {
              "type": "string",
              "pattern": "^dp1/\\d+\\.\\d+$"
            },
            "itemMap": {
              "type": "object"
            }
          }
        }
      }
    }
  },
  "$defs": {
    "DisplayAt": {
      "description": "ISO 8601 subset when this item becomes eligible for playback. Local datetime without timezone: display-locale local. RFC 3339 date-time with Z or offset (hours 00-23, minutes 00-59): absolute/global. Date-only (YYYY-MM-DD) is not accepted. Top-level item field (same level as source), not inside display. Patterns are syntactic only; invalid calendar values are rejected at resolve time.",
      "oneOf": [
        {
          "title": "Local datetime without timezone (display-locale local)",
          "type": "string",
          "pattern": "^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])T([01]\\d|2[0-3]):[0-5]\\d:[0-5]\\d(\\.\\d+)?$"
        },
        {
          "title": "Absolute datetime with timezone",
          "type": "string",
          "pattern": "^\\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\\d|3[01])T([01]\\d|2[0-3]):[0-5]\\d:[0-5]\\d(\\.\\d+)?(Z|[+-]([01]\\d|2[0-3]):[0-5]\\d)$"
        }
      ],
      "examples": [
        "2026-07-21T00:00:00",
        "2026-07-21T00:00:00Z",
        "2026-07-21T09:00:00+07:00"
      ]
    },
    "Note": {
      "type": "object",
      "description": "Experimental intermission card (may change or be deprecated)",
      "required": ["text"],
      "properties": {
        "text": {
          "type": "string",
          "minLength": 1,
          "maxLength": 500
        },
        "duration": {
          "type": "number",
          "default": 20,
          "exclusiveMinimum": 0
        },
        "title": {
          "type": "string",
          "minLength": 1,
          "maxLength": 200
        },
        "author": {
          "$ref": "https://dp1.feralfile.com/schemas/v1.2.0/ref-manifest.json#/$defs/Entity"
        }
      }
    },
    "Satellite": {
      "type": "object",
      "required": ["playlist", "kind"],
      "properties": {
        "playlist": {
          "type": "string",
          "format": "uri"
        },
        "kind": {
          "type": "string"
        },
        "title": {
          "type": "string",
          "minLength": 1,
          "maxLength": 200
        },
        "note": {
          "type": "string",
          "minLength": 1,
          "maxLength": 2000
        }
      }
    }
  }
}
```

---

*This specification is maintained as part of the DP-1 protocol ecosystem. For questions, feedback, or contributions, please visit the project repository or contact the maintainers.*
