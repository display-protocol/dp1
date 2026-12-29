# DP-1 Specification (v2.0.0, draft)

*One signed document, the Channel: an ordered list of works, other channels, or both.*

**Status:** Draft. Not released; anything here may still change. The current version of DP-1 is [v1.2.0](../v1.2.0/spec.md).
**Schemas:** [`schemas/channel_with_extensions.json`](schemas/channel_with_extensions.json), which checks a whole document, and [`schemas/channel.json`](schemas/channel.json), its core part
**Examples:** [`examples/`](examples/README.md)

**MUST**, **MUST NOT**, **SHOULD** and **MAY** are requirements.

---

## 1 · Scope and terms

DP-1 1.x has two documents: a playlist, which holds works, and a channel, which holds the addresses of playlists. Version 2.0 has one. A channel holds works, child channels, or both, in order and with timing, to any depth.

The specification has two parts, as 1.x does:

- **Core**, §1 to §8: the channel document, the four kinds of entry, versions, order and timing, the publisher and signatures.
- **Extensions**, §9: the [Playlist Extension](../../extensions/playlists/playlist.md) and the [Content Rating Extension](../../extensions/content-rating/content-rating.md), used as they are published for 1.x. §9 says where their fields go in a channel and what differs.

| Term | Meaning |
|:-----|:--------|
| **Channel** | An ordered list of entries under one title. It is a signed document of its own, or it is written in place inside another channel. |
| **Entry** | One member of that list: a work or a child channel. |
| **Work** | An entry that names something to show, by `source`. |
| **Child channel** | An entry that is itself a channel. The channel whose list holds the entry is its **parent**. |
| **Live** | A child channel named by address: the latest version there. |
| **Pinned** | A child channel named by address and fixed to one document by `payloadHash`. |
| **In place** | A child channel written inside its parent, in the same document. |
| **Publisher** | The one party that owns a channel and may change it. |
| **Curator** | A person or organization credited on a channel. |

The words *playlist* and *item* appear below only where the text is about a 1.x document or quotes an extension written for 1.x.

**Carried over from 1.2.0.** The parts of 1.2.0 listed here apply unchanged; where they say *playlist* read *channel*, and where they say *playlist item* read *work*. Nothing else of 1.2.0 applies to a 2.0 document, except where the text below refers to it. The extensions are in §9.

| Subject | Defined in |
|:--------|:-----------|
| Display preferences | [1.2.0 §4](../v1.2.0/spec.md) |
| Reproduction, provenance | 1.2.0 §5, §6. The producer rule on `chainId` applies to every 2.0 document |
| Signature objects, algorithms, finding a key from `kid` | 1.2.0 §7.1, with the changes in §6 below. The legacy signature is not carried over |
| License modes, transport | 1.2.0 §7.2, §8 |
| Capsules | 1.2.0 §9, for a document that names no child by address. How a capsule carries live and pinned children is not defined in this draft |
| Ref Manifest, Profile, and the Entity that names a person or organization | [ref-manifest.md](../v1.2.0/ref-manifest.md), [profile.md](../v1.2.0/profile.md) |

---

## 2 · The channel document

```json
{
  "dpVersion": "2.0.0",
  "id": "0c9d2c5e-7a41-4f0b-9d55-3f6f0f5b8a01",
  "slug": "season-one",
  "title": "Season One",
  "created": "2026-12-28T00:00:00Z",
  "publisher": { "name": "Example Institution", "key": "did:key:z6Mk…" },
  "curators": [ { "name": "Alice Example" } ],
  "contents": [
    {
      "id": "5a0e6f0c-0d5c-4b57-8a52-6b1f3b0c9e01",
      "source": "https://cdn.example.com/season-one/intro.html",
      "duration": 60
    },
    {
      "id": "5a0e6f0c-0d5c-4b57-8a52-6b1f3b0c9e02",
      "channel": "https://feed.example.com/api/v2/channels/episode-one",
      "displayAt": "2027-01-02T09:00:00-08:00"
    },
    {
      "id": "5a0e6f0c-0d5c-4b57-8a52-6b1f3b0c9e03",
      "channel": "ipfs://bafkrei…",
      "payloadHash": "sha256:…",
      "displayAt": "2027-02-06T09:00:00-08:00"
    }
  ],
  "signatures": [ … ]
}
```

| Field | Type | Required | Meaning |
|:------|:-----|:---------|:--------|
| `dpVersion` | string | **REQUIRED** | Exactly `2.0.0` (§4). |
| `id` | string (UUID) | **REQUIRED** | Identity of the channel. **MUST** stay the same in every version of it. |
| `title` | string | **REQUIRED** | Display name, 1–200 characters. |
| `created` | string (RFC 3339) | **REQUIRED** | When the channel was created. |
| `publisher` | Entity | **REQUIRED** | Exactly one. `key` is required on it (§6). |
| `contents` | array | **REQUIRED** | The entries, in playing order. At least one (§3). |
| `signatures` | array | **REQUIRED** | **MUST** include the publisher's. A feed signature is optional (§6). |
| `slug` | string | OPTIONAL | Name used in the channel's address: lowercase letters, digits and single hyphens. |
| `defaults` | object | OPTIONAL | `duration`, `display` and `license` for the works directly in this channel's `contents`. **MUST NOT** be applied to a child channel or to anything inside one. |

A channel document **MAY** also carry extension fields, such as `curators` above. §9.1 lists them.

**Names that are refused.** `items`, `playlists`, `version`, `visibility`, `dynamicQuery` and `signature` belong to 1.x documents. A 2.0 document that carries one of them, at the top level or on a child channel in place, is invalid.

**Unknown members.** A document **MAY** carry other members. One that is not defined here **MUST** be ignored, and **MUST** be kept when the document is passed on: every member is part of what was signed.

---

## 3 · Works and child channels

Every entry is exactly one of four kinds. The fields it carries say which.

| Kind | Recognized by | Which version plays |
|:-----|:--------------|:--------------------|
| Work | `source` | – |
| Child channel, live | `channel`, no `payloadHash` | the latest at the address |
| Child channel, pinned | `channel` and `payloadHash` | only the one whose hash is `payloadHash` |
| Child channel, in place | `contents` | the one written in the document |

An entry has exactly one of `source`, `channel` and `contents`. An entry with two of them, or with none, is invalid.

| Field | Work | Live | Pinned | In place | Meaning |
|:------|:-----|:-----|:-------|:---------|:--------|
| `id` | **REQUIRED** | **REQUIRED** | **REQUIRED** | **REQUIRED** | UUID, unique within the `contents` that holds the entry. The same `id` **MAY** appear in another `contents` of the document, such as one work in two children in place; those are separate entries. A publisher **MUST** keep it when updating the channel. |
| `source` | **REQUIRED** | refused | refused | refused | URI of the work. |
| `channel` | refused | **REQUIRED** | **REQUIRED** | refused | Absolute URI of the child: a 2.0 channel, a 1.x channel or a 1.x playlist. |
| `payloadHash` | refused | refused | **REQUIRED** | refused | Hash of the child's signed content (§3.3). |
| `contents` | refused | refused | refused | **REQUIRED** | The child's own entries, at least one, each of any of the four kinds (§3.4). |
| `duration` | OPTIONAL | OPTIONAL | OPTIONAL | OPTIONAL | Seconds, greater than zero (§5). |
| `title` | OPTIONAL | refused | refused | **REQUIRED** | Work: as on a 1.x playlist item. In place: the child's display name, 1–200 characters. |
| `defaults` | – | – | – | OPTIONAL | As on a channel document (§2). It has no meaning on the other kinds. |
| `slug`, `license`, `display`, `ref`, `override`, `repro`, `provenance` | OPTIONAL | refused | refused | refused | As on a 1.x playlist item. |

An entry **MAY** also carry extension fields: `displayAt` and `note` on every kind, others on some (§9.1).

A live or pinned child has its title, credits and description in its own document, so the entry does not carry them.

### 3.1 Work

The optional fields of a work mean what they mean in 1.2.0 §3.2. Values resolve in the same order, the last one set winning: `defaults` of the channel whose `contents` holds the work, `ref`, the work's own fields. An `inlineManifest` comes just before `ref` (Playlist Extension §3.6).

### 3.2 Child channel by address

A publisher **SHOULD** name a child channel by its address, live or pinned, rather than write it in place: the parent stays small, and the child is a document of its own that any channel can name. A channel with children in place (§3.4) is as valid as any other.

### 3.3 Pinned child channel

A pinned child is the document whose hash is `payloadHash`, and no other. The hash is computed by the rules of the child's own version: §6.2 for a 2.0 channel, 1.2.0 §7.1 for a 1.x document. It is the value the child's own signatures carry as `payload_hash`. It does not cover those signatures, so one added later does not change it.

- A pin fixes one document. A child in place is part of that document and is fixed with it; a live child inside it stays live.
- The address **SHOULD** always serve that document: a content address such as `ipfs://`, or an address where the host keeps old versions.

### 3.4 Child channel in place

A channel can also be written inside its parent. This is for a small child that has no document of its own, such as a few works under one title: the publisher does not have to publish it somewhere first.

```json
{
  "id": "5a0e6f0c-0d5c-4b57-8a52-6b1f3b0c9e02",
  "title": "Episode One",
  "displayAt": "2027-01-02T09:00:00-08:00",
  "contents": [
    {
      "id": "5a0e6f0c-0d5c-4b57-8a52-6b1f3b0c9e21",
      "source": "https://cdn.example.com/episode-one/a/index.html",
      "duration": 300
    }
  ]
}
```

- It is part of the document that holds it. It belongs to that document's publisher, is covered by that document's signatures, and follows that document's version.
- `dpVersion`, `publisher`, `signatures`, `created` and `satellites` belong to a channel document and are refused on it. Its `curators` are a credit, as anywhere.
- It has no address, so no other document can name it. To be used in more than one place, or to be published by somebody else, a channel needs a document of its own.
- To change it, the publisher changes and signs the document that holds it.
- It may hold any of the four kinds of entry, another child in place included. An invalid entry anywhere inside it makes the whole document invalid.

---

## 4 · Version

A 2.0 document has `dpVersion` exactly `2.0.0`. Each document, a child named by address included, follows the rules of the version it declares.

---

## 5 · Order and timing

- **Order.** `contents` is the playing order. A child channel stands at its place in that order: its own contents play once, then the parent goes on.
- **`duration`.** On a work, how long it is shown. On a child channel, the most time it is given.
- **`displayAt`.** It has the meaning given in [Playlist Extension §3.5](../../extensions/playlists/playlist.md), and counts only in the `contents` that holds the entry. It is part of what a 2.0 document says, so honoring it is not optional, although §3.5.5 of the extension lets it be ignored.
- **1.x children.** A child may be a 1.x playlist or a 1.x channel, which keeps its 1.x meaning. A 1.x document cannot hold a 2.0 channel.

How many levels a client opens, and what it does with a channel that contains itself, is up to the client.

---

## 6 · Publisher, curators, signatures

### 6.1 Who is who

| Party | Named by | Right |
|:------|:---------|:------|
| Publisher | `publisher`, exactly one, with `key` | owns the channel and every child in place inside it; the only one who may change them |
| Curator | `curators` | none; a credit |
| Feed, institution, agent, licensor | a signature with that `role` | none; a statement by the signer |

`publisher.key` is a DID in any form a `kid` may take in 1.x. A curator's `key` is optional and gives no right.

**The publisher's signature is the one whose `kid` equals `publisher.key`.** They are compared as strings, except that the address in a `did:pkh:eip155` identifier is case-insensitive. The publisher **SHOULD** write `publisher` as its `role`, but `role` does not decide who the publisher is: anyone can write a role.

### 6.2 What is signed

A signature object has the fields it has in 1.x:

| Field | Meaning |
|:------|:--------|
| `alg` | `ed25519`, `eip191`, `ecdsa-secp256k1` or `ecdsa-p256` |
| `kid` | the signing key, as a DID |
| `ts` | when the signature was made |
| `payload_hash` | hash of the signed content: `sha256:` and 64 lowercase hex digits |
| `role` | `publisher`, `feed`, `curator`, `agent`, `institution` or `licensor` |
| `sig` | the signature, base64url without padding |

The hash and the signature are made in this order:

1. Take the whole document without `signatures`. Children in place are part of it.
2. Write it in canonical form, JCS ([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)), as UTF-8 with no BOM, followed by one line feed (byte `0x0A`).
3. Hash those bytes with SHA-256. `payload_hash` is the result written as text.
4. Sign the 32 bytes of the hash, not the text in `payload_hash`. With `eip191` those 32 bytes are the message.

These are the bytes 1.x documents are signed over. 1.2.0 §7.1 mentions the line feed only as "LF line terminators"; it is spelled out here because a hash made without it matches no other implementation.

### 6.3 What makes a channel valid

A 2.0 channel is valid only when all of these hold:

1. It is valid under [`schemas/channel_with_extensions.json`](schemas/channel_with_extensions.json), extension fields included, and no entry `id` repeats within one `contents`, at any depth.
2. It has a signature whose `kid` equals `publisher.key`.
3. That signature's `payload_hash` equals the hash computed from the document, and its `sig` verifies with the key `kid` names.

Only the publisher's signature decides validity. Another signature that is missing or does not verify does not make the channel invalid.

The signatures do not cover a live or pinned child, which is a document of its own with its own signatures. They do cover a child in place, which has none.

### 6.4 Changing a channel

A new version of a channel is a new document with the same `id` and the same `publisher.key`, signed by that key. A channel that needs another publisher is a new channel, with a new `id`.

---

## 7 · Address on the feed

| Request | Returns |
|:--------|:--------|
| `GET /api/v2/channels` | a page of the feed's 2.0 channels |
| `GET /api/v2/channels/{id}` | the channel document, whole and as signed |
| `GET /api/v2/channels/{slug}` | the same, for a channel that has a `slug` on this feed |

- The list takes `publisher`, `curator`, `limit` and `offset`, and answers `total`, `limit`, `offset` and `channels`, as the 1.x list does (Channel Extension §6.1). Each member of `channels` has `id`, `title`, `publisher` and `created`, and `slug`, `curators` and `coverImage` when the channel has them.
- `/api/v2` serves 2.0 documents only. `/api/v1/*` is unchanged and keeps serving 1.x documents at the addresses they have today.
- A child in place has no address and is not listed on its own. It is served inside the document that holds it.
- A channel does not need a feed. It may live on IPFS or in a file, which is why a feed signature is optional.
- `/api/v2/channels/{id}` serves the latest version, as a live child needs. A pinned child needs an address that keeps serving one document (§3.3). How a feed offers one is not defined in this draft.

---

## 8 · Compatibility with 1.x

1.x documents do not change. Every one stays valid, byte for byte, at the same address, with the same signatures and the same party who may change it. `visibility`, `dynamicQuery` and the legacy signature keep their meaning inside 1.x documents.

A 1.x document is brought to 2.0 as a new channel, with a new `id` and its publisher's signature. The old document stays at its address.

| 1.x | 2.0 |
|:----|:----|
| playlist, channel | channel |
| playlist item | work |
| `items`, `playlists` | `contents` |
| `version` on a channel | `dpVersion` |
| fields of the Playlist Extension and the Content Rating Extension | the same fields, except `visibility` and `dynamicQuery` |
| a playlist belongs to its curator | a channel belongs to its publisher |
| a channel names each playlist by address | a channel names a child by address or holds it in place |
| item `id` optional | entry `id` required |
| `slug` required on a channel | `slug` optional |
| feed signature required on a channel | optional |
| `visibility`, `dynamicQuery`, `signature` | none |

Both 1.x schemas require a list that 2.0 does not have, `items` or `playlists`, so every 2.0 channel is invalid under them.

---

## 9 · Extensions

This part defines no field. It says which extension fields a 2.0 channel uses, where they go, and what differs from the extensions' own text.

| Extension | Used for |
|:----------|:---------|
| [Playlist Extension](../../extensions/playlists/playlist.md) v0.2.0 | `note`, `displayAt`, `inlineManifest`, `renditions`, `curators`, `summary`, `coverImage`, `links`, `openAt`, `satellites` |
| [Content Rating Extension](../../extensions/content-rating/content-rating.md) v0.1.0 | `contentRating`, `contentReasons` |

- Both are written for 1.x. Where they say *playlist* read *channel*; where they say *playlist item* read *entry*, or *work* for a field only a work has. The core sections they cite are those of 1.2.0, and §6 above replaces 1.2.0 §7.1.
- Each field keeps the meaning its extension gives it, except where §5 or §9.2 says otherwise.
- The [Channel Extension](../../extensions/channels/channel.md) is for 1.x channels only. What it added is in the core now.

### 9.1 Where each field goes

At every depth, all of them optional:

| Field | Channel document | Child in place | Live or pinned child | Work | Defined in |
|:------|:-----------------|:---------------|:---------------------|:-----|:-----------|
| `note` | yes | yes | yes | yes | Playlist Extension §3.4 |
| `displayAt` | – | yes | yes | yes | Playlist Extension §3.5 |
| `curators`, `summary`, `coverImage`, `links`, `openAt` | yes | yes | – | – | Playlist Extension §3.2, §3.3 |
| `satellites` | yes | refused | – | – | Playlist Extension §3.8 |
| `inlineManifest`, `renditions` | – | refused | refused | yes | Playlist Extension §3.6, §3.9 |
| `contentRating`, `contentReasons` | – | refused | refused | yes | Content Rating Extension §3 |

- **–** means the field has no meaning there. It is ignored like any member that is not defined (§2).
- `visibility` and `dynamicQuery` stay in the Playlist Extension for 1.x playlists. A 2.0 channel refuses them (§2).
- A content label belongs to one work. The works inside a child channel are labeled one by one.

### 9.2 What differs

| The extension says | In a 2.0 channel |
|:-------------------|:-----------------|
| `satellites[].playlist` is the address of a playlist, which stays a member of `channel.playlists[]` (Playlist Extension §3.8) | The member keeps its name, and may also name a 2.0 channel or a 1.x channel. A satellite is not an entry: only `contents` says what the channel holds |
| A consumer that does not implement Content Rating accepts its fields unread (Content Rating Extension §4.4) | The shape of its fields is part of what makes a 2.0 document valid (§6.3), so a malformed label makes the document invalid |

### 9.3 Validation

[`schemas/channel_with_extensions.json`](schemas/channel_with_extensions.json) applies `channel.json` and the schemas of both extensions, unmodified, to the document and to every entry at every depth. `channel.json` alone checks the core part only; it does not make a document valid.
