# DP-1 Ref Manifest Specification (v0.1.0)

## Purpose

The `ref` manifest defines an **optional, data-only extension** to DP-1 playlist items. It carries structured metadata and playback control preferences that can be interpreted by compliant players. This design allows richer artwork descriptions and display guidance without depending on a live network connection.

---

## 1. Placement in Playlist

Within a DP-1 playlist item:

```json
{
  "source": "ipfs://bafy.../index.html",
  "provenance": { "type": "onChain", "contract": { "chain": "evm", "chainId": "eip155:1", "standard": "erc721", "address": "0x...", "tokenId": "1234" } },
  "ref": "ipfs://bafy.../ref.json", // ipfs:// or https://... (content-addressed preferred)
  "refHash": "abcd" // Required if the ref is not content-addressed
}
```

When `ref` uses HTTPS, the `refHash` field is required for integrity.

---

## 2. Goals

* **Deterministic merging:** predictable behavior across devices and players.
* **Integrity-safe:** content-addressed or hash-pinned to prevent drift.
* **Forward-compatible:** uses semantic versioning for evolvability.

---

## 3. Manifest Envelope

```json
{
  "refVersion": "0.1.0",               // semantic version of manifest schema
  "id": "ref-7c3d",                    // unique identifier (for caching)
  "created": "2025-10-13T01:23:45Z",   // RFC3339 timestamp
  "locale": "en",                      // default locale

  "metadata": { ... },
  "controls": { ... },
  "i18n": { ... }
}
```

---

## 4. Metadata Block

Carries human-readable information used for labeling, crediting, and exhibition.

```json
"metadata": {
  "title": "Work Title",
  "artists": [
    {
      "name": "Full Name",                     // full name; also shown when alias is absent (see §4.2)
      "alias": "Display Name",                  // optional: the name they go by (see §4.2)
      "id": "3b1f0a52-6f0e-4a56-9d3c-0d3d6d3a1c11", // identity of the person: a UUID (1.5.0, see §4.2)
      "slug": "artist-name",                  // label of the person's profile page (1.5.0)
      "addresses": ["0x…", "tz1…"],           // the only cross-producer identity
      "ref": "https://.../profile.json",      // optional signed profile, not hash-pinned (1.4.0; needs a UUID id since 1.5.0)
      "avatar": { "uri": "ipfs://.../avatar.jpg", "sha256": "..." },
      "biographies": [ { "text": "One paragraph...", "source": "Publisher", "sourceUrl": "https://..." } ],
      "location": "City, Country",
      "links": [ { "type": "website", "url": "https://..." }, { "type": "profile", "url": "https://..." } ]
      // "url" (1.0.0) is deprecated as of 1.1.0 — write a links entry of type "website" or "profile" instead
    }
  ],
  "creditLine": "© Artist, courtesy Feral File",
  "description": "One or two paragraphs...",
  "medium": {
    "type": "video",                          // what a catalog filters on (see 4.1)
    "details": ["Video (color, sound)", "1920 x 1080 pixels", "1 minute 19 seconds"]
  },
  "tags": ["computational", "generative"],
  "thumbnails": {
    "small": { "uri": "ipfs://.../thumb_s.jpg", "w": 320,  "h": 180, "sha256": "..." },
    "large": { "uri": "ipfs://.../thumb_l.jpg", "w": 1280, "h": 720, "sha256": "..." },
    "xlarge": { "uri": "ipfs://.../thumb_l.jpg", "w": 1280, "h": 720, "sha256": "..." },
    "default": { "uri": "ipfs://.../thumb_l.jpg", "w": 1280, "h": 720, "sha256": "..." }
  }
}
```

All text fields are UTF-8 encoded and localizable through the `i18n` block.

Within `thumbnails`, each entry requires only `uri`. `w` and `h` are **optional**: when present they are the intrinsic image dimensions in pixels; producers that only hold a bare thumbnail URL omit them rather than guess. Consumers **MUST** treat `w` and `h` as possibly absent.

### 4.1 Medium — what the work is made of

A gallery page says what a work is made of twice over: once as a type it filters
the catalog by, and once as the lines a reader sees under the title. The two are
not the same string. `type` is the filter — a closed enumeration, so a consumer
groups works without parsing prose, and omitted where the producer does not know
it. `details` is the reading: short lines in the order they are shown, each one
fact — the format with its color and sound, the dimensions, the duration, the
technique, the toolchain. A producer writes as many as it has and no more; a
consumer renders them in order and **MUST NOT** reorder or parse them.

Neither field is a title or a description, and `details` is not a place for
sentences: a line is a label, bounded at 200 characters, and at most eight lines
describe one work. A consumer that reads only `type` still groups the work
correctly; one that reads only `details` still shows what a visitor reads on the
page today.

### 4.2 Artist entries — the Entity model

An artist entry is an **Entity**: the one model DP-1 uses wherever a document names someone. As of refVersion 1.2.0 the same model is used for `curators[]` and `note.author` in the Playlists extension and for `curators[]` and `publisher` in the Channels extension, so an artist, a curator, a partner and a publisher carry the same fields. It is defined once, as `$defs/Entity` in `schemas/ref-manifest.json`; `$defs/Artist` refers to it so existing references keep resolving.

Only `name` is required. `addresses`, `avatar`, `biographies` and `links` were added in refVersion 1.1.0, `key`, `role` and `location` in 1.2.0, `ref` in 1.4.0, `slug` in 1.5.0, and `alias`, added in place within 1.5.0; together with `id` and `url` they describe the person or organization rather than the work, so they carry a different contract from the rest of the block.

| Field | Contract |
|:------|:---------|
| `name` | Full name. Also what is displayed when `alias` is absent, so a producer that does not publish a full name writes the display name here. Required but **MAY** be empty: a wallet-based publisher can emit its signing identity unnamed. Consumers **MUST NOT** reject a document because a name is empty. |
| `alias` | Display name: the name the person or organization goes by, such as a stage name or a short form. **Optional**; non-empty when present. Consumers **SHOULD** display `alias` when present, else `name`, else `key`. A producer **SHOULD** omit it when it would only repeat `name`. It is a label, not an identifier: consumers **MUST NOT** merge or tell apart entities by it. |
| `key` | A DID (`did:<method>:…`). **Optional.** The key whose signature on a Profile of this `id` counts as the subject's own ([profile.md](profile.md) §4.3); absent when the subject does not sign their own Profile. It says nothing about who the person is. Signatures carry their own `kid` and are never verified against `key`. |
| `role` | One of `artist`, `curator`, `partner`, `sponsor`, `publisher`, `other`. Omitted, the role follows the position — `metadata.artists[]` is `artist`, `curators[]` is `curator`, `publisher` is `publisher` — so it is written only where the position does not already say it, such as a partner listed in `curators[]`. A consumer that does not read `role` treats the entity by its position. |
| `location` | Where the person or organization is based, as free text (for example a city and country). |
| `id` | The identity of a named person: an individual, a group or an organization (a joint credit is one person). A **UUID** (lowercase canonical form, 8-4-4-4-12 hex digits, no URI form) is globally unique and is the identity that `ref` and a Profile bind to; consumers compare it as a string after lowercasing. Any other value is an opaque label scoped to its producer, identifies exactly one artist for that producer, and cannot carry `ref`. An empty `id` means nothing at all. |
| `slug` | Optional label of the person's profile page, for links: lowercase letters, digits and single hyphens (`^[a-z0-9]+(-[a-z0-9]+)*$`), 1 to 100 characters. **Not an identity**: whoever hosts the page mints it, two hosts may use one slug for two people, and a consumer never compares or merges by slug; it resolves the slug to an `id` in the host's own data. An accepted Profile supplies it like `name`. |
| `addresses` | **A cross-producer correlation, not an identity.** Raw wallet addresses the producer attributes to the artist — EVM (`0x…`) and Tezos (`tz1`, `tz2`, `tz3`, `tz4…`) forms are distinguished by shape, so no chain field is carried: an externally owned account's key pair is chain-independent, so one EVM address is one identity wherever it mints. That reasoning stops at accounts: a contract address names a contract only together with its network, which is why `provenance.contract` carries `chainId` (core §6) and `addresses` does not. Contract addresses — Tezos `KT1…`, or an EVM collection contract — name a collection, not a person, and **MUST NOT** be listed; a collection belongs in `provenance.contract`. Producers **SHOULD** include the externally owned account that minted or is credited on-chain for the work. Consumers **MUST** compare EVM addresses case-insensitively and Tezos addresses as-is. |
| `avatar` | A `Thumbnail` (§4): `uri` required, `w`/`h`/`sha256` optional. |
| `biographies` | Ordered by the producer's preference; when only one fits, show the first. `text` is plain text with no markup. `source`/`sourceUrl` attribute where the text was taken from and are omitted when unknown. |
| `links` | `type` is one of `website`, `twitter`, `instagram`, `profile`, `publication`, `article`, `event`, `news`, `other`; any other value is invalid, so a destination the enumeration does not name is written as `other`. `profile` is the producer's own page about the entity — the page a consumer links a name to; `publication` is writing by or about the entity. `url` is always a full URL, never a bare handle, so players carry no per-network URL rules. Optional `title` labels the destination and optional `date` (RFC 3339 date-time) dates it, such as a publication's release. Optional `thumbnail` is a representative image for the destination — an article's cover, a video's still — as the same `Thumbnail` object used for `avatar` and `metadata.thumbnails`, so a consumer renders it with the code it already has. Optional `authors` credits who wrote or presented it, as Entity entries, the way `metadata.artists[]` credits a work. |
| `ref` | **Optional** absolute URI of a signed profile of this entity ([Profile](profile.md)). Requires `id`, a UUID: the profile is bound to the subject's identity, not to where it is hosted, and a consumer does not follow `ref` on an entry without it. Unlike an item's `ref` it has no `refHash`: the profile is meant to change, and its own signature protects it. A consumer that does not resolve it, or does not accept what it finds, uses the inline members. |
| `url` | **Deprecated as of 1.1.0.** The 1.0.0 single profile URL. It remains valid for backward compatibility but **SHOULD NOT** be emitted by new manifests; write a `links` entry of type `website` or `profile` instead. A producer that still emits both **MUST** keep `url` equal to that entry. Consumers read `links` first and fall back to `url` only when `links` is absent or empty. |

**Publish a full name only with consent.** A full name can be a private legal name, and a signed document that has been published is hard to retract: copies keep verifying after the producer has changed or withdrawn it. A producer **SHOULD** publish a full name that differs from the display name only with the consent of the person it names. Without that consent it writes the display name as `name` and omits `alias`. A consumer built before `alias` shows `name`, so it shows the full name wherever one is written.

**Identity is a claim, not a fact.** A UUID `id` is the cross-producer identity of a person; it is the claim of whoever signs the document. `addresses` is covered by whatever signs or hashes the manifest, so it is exactly as trustworthy as its producer. A wallet may be shared — collectives, studios and collaborative mints all mint from one address — so two producers whose lists overlap on an address have **not** thereby described one artist. Consumers **MUST NOT** merge two artist records solely because their `addresses` intersect; they combine the producer's claim with their own registry and with the trust they extend to that producer. What `addresses` does settle is attribution of *this work* to *this entry*: a consumer that indexes works by wallet **MAY** list the work under every artist record its own registry holds for that wallet — two records that share a wallet each receive the work; they are not thereby merged into one.

**Profile fields are a snapshot.** Avatar, biographies and links change independently of the work and of the manifest that pins them. They are the offline fallback, not the source of truth: consumers **MAY** replace them with fresher data — from the profile `ref` names, under the acceptance rules of [profile.md](profile.md) §4.2, or from a registry keyed by `addresses` — and producers **SHOULD NOT** reissue a manifest solely because a profile field drifted.

---

## 5. Controls Block

Defines display preference.

```json
"controls": {
  "display": {
    "scaling": "fit|fill",
    "margin": "0px", 
    "background": "#000000",
    "autoplay": true,
    "loop": false,
    "imageRendering": "auto",
    "interaction": {
        "keyboard": [],
        "mouse": {}
    }
  },
  "safety": {
    "orientation": ["landscape", "portrait", "any"],
    "maxCpuPct": 90,
    "maxMemMB": 1024
  },
  "permissions": ["camera", "microphone"]
}
```

`display.imageRendering` (`auto` | `pixelated`, added in refVersion 1.2.0) sets how raster images are resampled when scaled: `pixelated` keeps hard pixel edges for pixel art and bitmaps, `auto` lets the player smooth. It is independent of `scaling`, which decides how the artwork fits, and matches `imageRendering` in the playlist item's `display` (core spec §4).

`permissions` (added in refVersion 1.2.0) lists the device capabilities the work needs to run as intended — `camera`, `microphone`. A player that cannot grant one **SHOULD NOT** start the work silently; it **SHOULD** show why the work cannot play.

## 6. Localization (`i18n`)

Provides localized text overrides for specific languages.

```json
"i18n": {
  "ja": {
    "title": "日本語タイトル",
    "description": "説明...",
    "creditLine": "クレジット..."
  }
}
```

The player should use the default locale first; if not available, fall back to the manifest’s specified locale; if still unavailable, use the en locale as the final default. This ensures robust localization and a predictable fallback order.

---

## 7. Merging Order

When applying values at runtime:

1. Player defaults
2. Playlist-level defaults
3. `ref.controls`
4. User/runtime overrides (if allowed)

Last-write-wins within the same key path. Playback must continue even if some blocks fail validation.

---

## 8. Integrity & Validation

* Prefer **content-addressed URIs** (IPFS, Arweave).
* If using HTTPS, include a `sha256` checksum.
* Players must refuse to load manifests failing hash checks.
* Manifests are **data-only** — no code execution or scripts.
* Recommended maximum size: **64 KB uncompressed**.

---

## 9. Offline Behavior

* `ref`: may be cached for reuse; revalidate via CID or hash.
* Thumbnails and assets are cached similarly.

Players must remain fully functional even when manifests are unavailable.

---

## 10. Minimal Example

```json
{
  "refVersion": "1.0.0",
  "id": "ref-minimal-01",
  "created": "2025-10-13T00:00:00Z",
  "locale": "en",
  "metadata": {
    "title": "Untitled (Study)",
    "artists": [
      {
        "name": "A. Example"
      }
    ],
    "thumbnails": {
        "default": { "uri": "ipfs://.../thumb_l.jpg", "w": 1280, "h": 720, "sha256": "..." }
    }
  },
  "controls": {
    "display": {
      "scaling": "fit|fill",
      "interaction": {
        "keyboard": [],
        "mouse": {}
      }
    },
    "safety": {
      "orientation": [
        "landscape",
        "portrait"
      ],
      "maxCpuPct": 90,
      "maxMemMB": 1024
    }
  }
}
```

---

## 11. Security Requirements

* Never execute or import code from a manifest.
* Treat `ref` fields as untrusted input.
* An Entity's `ref` is not hash-pinned; accept what it returns only under [profile.md](profile.md) §4.2.
* Maintain player sandbox boundaries regardless of manifest content.
* Hash-pin every non-content-addressed URI, except an Entity's `ref`.
* Ignore or warn on out-of-range values instead of failing.

---

## 12. Versioning

Field additions follow [Semantic Versioning 2.0](https://semver.org/):

* Minor version → backward-compatible extensions.
* Major version → breaking schema changes.

Players must ignore unknown fields from higher minor versions and continue playback.

* **1.5.0** — `Entity.ref` requires `id` (a UUID) instead of `key`; `id` may be a global identity; `key` is only the key whose signature on a Profile counts as the subject's own, and is optional. New optional `slug`, the label of a person's profile page. Additive for documents that already carry `id`, `key` and `ref` with a UUID `id`; a `ref` without a UUID `id` is invalid. See [profile.md](profile.md).
* **1.4.0** — Entity gains optional `ref`, the URI of a signed profile, and an entity that carries `ref` must carry `key` (superseded by 1.5.0; §4.2; [profile.md](profile.md), draft). Additive and ignorable: a consumer that predates it shows the inline members. A `ref` member that is not a string, or that appears without `key`, which was unchecked before, is now invalid.
* **1.2.0** — One **Entity** model for every place DP-1 names someone (§4.2): artist entries gain `key`, `role` and `location`, and the Playlists and Channels extensions use the same model for curators, partners, publishers and note authors, so curators gain `avatar`, `biographies` and `links`. `Link.type` gains `profile`, `publication`, `article`, `event` and `news`, and `Link` gains optional `title`, `date`, `thumbnail` and `authors`. `controls` gains `permissions` and `controls.display` gains `imageRendering` (§5). Additive for manifests: every 1.1.0 manifest remains valid. For the extensions, `key` becomes optional on curators and publishers — a loosening that a validator built for the old shape rejects, so producers relying on keyless entities need consumers on the new schema. The same version adds `metadata.medium` — a `type` from a closed enumeration for filtering and `details[]` for the lines a work's page shows (§4.1) — which is additive and ignorable.
* **1.1.0** — `metadata.artists[]` gains `addresses`, `avatar`, `biographies` and `links`; `id` is documented as producer-scoped; `url` is deprecated in favour of `links` (§4.2). Additive: every 1.0.0 manifest remains valid and a 1.0.0 consumer reads it unchanged. The one cost of the deprecation is that a 1.1.0 producer which follows the SHOULD NOT and omits `url` shows no profile link to a 1.0.0 consumer.

---

**End of DP-1 Ref Manifest Specification (v0.1.0)**
