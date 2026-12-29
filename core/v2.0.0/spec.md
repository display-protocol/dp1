# DP-1 Specification (v2.0.0, draft)

*One signed document, the Channel: an ordered list of works, other channels, or both.*

**Status:** Draft. Not released; anything here may still change. The current version of DP-1 is [v1.2.0](../v1.2.0/spec.md).
**Schemas:** [`schemas/channel_with_extensions.json`](schemas/channel_with_extensions.json), which checks a whole document, and [`schemas/channel.json`](schemas/channel.json), its core part
**Examples:** [`examples/`](examples/README.md)

**MUST**, **MUST NOT**, **SHOULD** and **MAY** are requirements. A **reader** is any software that reads a document: a player, a feed, a catalog, a site. A **player** is a reader that puts works on a screen.

---

## 1 · Scope and terms

DP-1 1.x has two documents: a playlist, which holds works, and a channel, which holds the addresses of playlists. Version 2.0 has one. A channel holds works, child channels, or both, in order and with timing. A document may nest to any depth; how many levels play is up to the player, at least 4 (§5.6).

The specification has two parts, as 1.x does:

- **Core**, §1 to §10: the channel document, the four kinds of entry, versions, playing nested channels, the publisher and signatures.
- **Extensions**, §11: the [Playlist Extension](../../extensions/playlists/playlist.md) and the [Content Rating Extension](../../extensions/content-rating/content-rating.md), used as they are published for 1.x. §11 says where their fields go in a channel and what differs.

| Term | Meaning |
|:-----|:--------|
| **Channel** | An ordered list of entries under one title. It is a signed document of its own, or it is written in place inside another channel. |
| **Entry** | One member of that list: a work or a child channel. |
| **Work** | An entry that names something to show, by `source`. |
| **Child channel** | An entry that is itself a channel. The channel whose list holds the entry is its **parent**. |
| **Live** | A child channel named by address that follows the latest version at its address (§5.3, rule 5). |
| **Pinned** | A child channel named by address and fixed to one version by `payloadHash`. |
| **In place** | A child channel written inside its parent, in the same document. |
| **Publisher** | The one party that owns a channel and may change it. |
| **Curator** | A person or organization credited on a channel. |
| **On show** | An entry that plays now: an *eligible item* in the Playlist Extension (§5.3). |
| **Pass** | One run through the entries on show, from the one it starts at to past the last. |

The words *playlist* and *item* appear below only where the text is about a 1.x document or quotes an extension written for 1.x.

**Carried over from 1.2.0.** This document replaces the document format, the versioning rule and the playback rules. The parts of 1.2.0 listed here apply unchanged; where they say *playlist* read *channel*, and where they say *playlist item* read *work*. The extensions are in §11.

| Subject | Defined in |
|:--------|:-----------|
| Display preferences | [1.2.0 §4](../v1.2.0/spec.md), except §4.1, which §5 below replaces |
| Reproduction, provenance | 1.2.0 §5, §6. The producer rule on `chainId` applies to every 2.0 document |
| Signature objects, algorithms, finding a key from `kid` | 1.2.0 §7.1, with the changes in §7 below. The legacy signature is not carried over |
| License modes, transport, error codes | 1.2.0 §7.2, §8, §14 |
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
| `dpVersion` | string | **REQUIRED** | Exactly `2.0.0`. Selects the rules the document is verified and played by (§4). |
| `id` | string (UUID) | **REQUIRED** | Identity of the channel. **MUST** stay the same in every version of it. |
| `title` | string | **REQUIRED** | Display name, 1–200 characters. |
| `created` | string (RFC 3339) | **REQUIRED** | When the channel was created. |
| `publisher` | Entity | **REQUIRED** | Exactly one. `key` is required on it (§7). |
| `contents` | array | **REQUIRED** | The entries, in playing order. At least one (§3). |
| `signatures` | array | **REQUIRED** | **MUST** include the publisher's. A feed signature is optional (§7). |
| `slug` | string | OPTIONAL | Name used in the channel's address: lowercase letters, digits and single hyphens. |
| `defaults` | object | OPTIONAL | `duration`, `display` and `license` for the works directly in this channel's `contents`. **MUST NOT** be applied to a child channel or to anything inside one. |

A channel document **MAY** also carry extension fields, such as `curators` above. §11.1 lists them.

**Names that are refused.** `items`, `playlists`, `version`, `visibility`, `dynamicQuery` and `signature` belong to 1.x documents. A 2.0 document that carries one of them, at the top level or on a child channel in place, is invalid.

**Unknown members.** A reader **MUST** ignore any other member it does not know, and **MUST** keep it when it passes the document on: every member is part of what was signed.

---

## 3 · Works and child channels

Every entry is exactly one of four kinds. The fields it carries say which.

| Kind | Recognized by | Which version plays |
|:-----|:--------------|:--------------------|
| Work | `source` | – |
| Child channel, live | `channel`, no `payloadHash` | the latest at the address |
| Child channel, pinned | `channel` and `payloadHash` | the one whose hash matches, and no other |
| Child channel, in place | `contents` | the one written in the document |

An entry has exactly one of `source`, `channel` and `contents`. An entry with two of them, or with none, is invalid.

| Field | Work | Live | Pinned | In place | Meaning |
|:------|:-----|:-----|:-------|:---------|:--------|
| `id` | **REQUIRED** | **REQUIRED** | **REQUIRED** | **REQUIRED** | UUID, unique within the `contents` that holds the entry. The same `id` **MAY** appear in another `contents` of the document, such as one work in two children in place; those are separate entries. A publisher **MUST** keep it when updating the channel: a player recognizes the entry by it (§5.5). |
| `source` | **REQUIRED** | refused | refused | refused | URI of the work. |
| `channel` | refused | **REQUIRED** | **REQUIRED** | refused | Absolute URI of the child: a 2.0 channel, a 1.x channel or a 1.x playlist. |
| `payloadHash` | refused | refused | **REQUIRED** | refused | Hash of the child's signed content (§3.3). |
| `contents` | refused | refused | refused | **REQUIRED** | The child's own entries, at least one, each of any of the four kinds (§3.4). |
| `duration` | OPTIONAL | OPTIONAL | OPTIONAL | OPTIONAL | Seconds, greater than zero. Work: how long it is shown. Child channel: the most time it is given (§5.2). |
| `title` | OPTIONAL | refused | refused | **REQUIRED** | Work: as on a 1.x playlist item. In place: the child's display name, 1–200 characters. |
| `defaults` | – | – | – | OPTIONAL | As on a channel document (§2). It has no meaning on the other kinds. |
| `slug`, `license`, `display`, `ref`, `override`, `repro`, `provenance` | OPTIONAL | refused | refused | refused | As on a 1.x playlist item. |

An entry **MAY** also carry extension fields: `displayAt` and `note` on every kind, others on some (§11.1).

A live or pinned child has its title, credits and description in its own document, so the entry does not carry them.

### 3.1 Work

The optional fields of a work mean what they mean in 1.2.0 §3.2. Values resolve in the same order, the last one set winning: `defaults` of the channel whose `contents` holds the work, `ref`, the work's own fields. An `inlineManifest` comes just before `ref` (Playlist Extension §3.6).

### 3.2 Child channel by address

A publisher **SHOULD** name a child channel by its address, live or pinned, rather than write it in place:

```json
{
  "id": "5a0e6f0c-0d5c-4b57-8a52-6b1f3b0c9e02",
  "channel": "https://feed.example.com/api/v2/channels/episode-one",
  "displayAt": "2027-01-02T09:00:00-08:00"
}
```

- The parent stays small, however much the child holds. A child in place adds everything it holds to the parent, and after any change, however small, the publisher signs the whole document again and every reader downloads all of it again.
- The child is a document of its own. It is published and changed on its own, whoever publishes it, and any number of channels can name it.
- A live child follows its address: when its publisher updates it, the parent does not change, and a player picks the update up when it enters the child, unless it checked the child within the last 5 minutes (§5.3, rule 5). A pinned child stays at one version (§3.3).

This is advice to publishers, not a condition a reader checks. There is no size limit, and a channel with children in place (§3.4) is as valid as any other.

### 3.3 Pinned child channel

`payloadHash` is the hash of the child document computed by the rules of the child's own version: §7.2 for a 2.0 channel, 1.2.0 §7.1 for a 1.x document. It is the same value the child's own signatures carry as `payload_hash`. It does not cover the child's signatures, so a signature added later does not break the pin.

- A player **MUST** compute the hash from the document it fetched, never read it from the document's signatures. When it differs from `payloadHash`, the player **MUST** skip the entry (rule 6 in §5.3).
- A matching hash does not replace verification. The child is still verified by its own version's rules.
- A pin fixes one document. A child in place is part of that document and is fixed with it; a live child inside it stays live.
- The address **SHOULD** always serve that version: a content address such as `ipfs://`, or an address where the host keeps old versions. Behind an address that moves on, the pin stops playing once the child is updated.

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

The version of a document decides how it is verified and how it is played. A reader **MUST** read the version before anything else:

```
document → read the version → verify by that version's rules → play by that version's rules
```

A reader **MUST** compare the version by its exact value with the versions it knows. These are the ones published so far, and 2.0.0:

| The document has | It is | Verify and play by |
|:-----------------|:------|:-------------------|
| `dpVersion` `2.0.0` | a channel | this specification |
| `dpVersion` `1.0.0`, `1.0.1`, `1.1.0` or `1.2.0` | a 1.x playlist | the 1.x rules: [1.2.0](../v1.2.0/spec.md) and the extensions it uses |
| no `dpVersion`, but `playlists`, and `version` `1.0.0` or `1.1.0` | a 1.x channel | the [Channel Extension](../../extensions/channels/channel.md) |
| any other version, or none | refused | – |

- A reader **MUST** refuse any other document, and **SHOULD** name the version it found. It **MUST NOT** try the rules of another version instead. A child it refuses is skipped (rule 9 in §5.3). The playlists a 1.x channel names are documents too, and are checked the same way.
- A reader **MUST NOT** accept a range, such as every version that starts with `2.` or with `1.`. Several versions may share the same rules, as the 1.x ones above do, but each is accepted by name.
- A later version says in its own specification which rules its documents use. A reader accepts them once it has been updated to know that version. **So readers have to be updated before documents of a new version are published**; until then they refuse those documents, however small the change.
- This is stricter than 1.2.0 §12, which it replaces for a 2.0 reader: there a player only warns, and only when the major number differs.
- `dpVersion` and `version` are part of the signed content, so changing one breaks the signatures.
- Rules that only 1.x has, such as `dynamicQuery` and the legacy signature, apply to 1.x documents only.

---

## 5 · Playing a 2.0 channel

### 5.1 The walk

```
open a channel
  → read its version → verify it by that version      (a child in place: done with the document that holds it)
  → find the entries on show and the one to start at
  → walk them in order, from there
        work           → show it until it ends
        child channel  → open it, run one pass, come back
  → past the last entry:  the channel the viewer opened → go on from the first one on show
                          a child channel               → tell the parent the pass is done
```

### 5.2 When an entry ends

| Entry | With `duration` | Without `duration` |
|:------|:----------------|:-------------------|
| Image, HTML, generative work | when `duration` is up | never by itself |
| Video or audio, `display.loop` true (the default) | repeats until `duration` is up | never by itself |
| Video or audio, `display.loop` false | at the end of the file or when `duration` is up, whichever is first | at the end of the file |
| Child channel | at the end of one pass or when `duration` is up, whichever is first | at the end of one pass |

For a work, `duration` includes the value inherited from `defaults` (§3.1). For a child channel it is only what the entry itself says.

**Never by itself** means the work stays until the viewer presses Next, the `duration` of a child channel entry above it is up, or a new time arrives (rule 3). A child channel that holds such a work never finishes its pass. A publisher **SHOULD** set `duration` on an entry whose child may hold one.

### 5.3 Rules

Which entries are on show, and at which one a channel starts, is `displayAt` scheduling: [Playlist Extension §3.5](../../extensions/playlists/playlist.md), applied to each `contents` on its own. In 2.0 it is not optional: **a player MUST implement it**. A player that ignored `displayAt` would show works before their time.

The **current release** is the extension's: the entries of the most recent `displayAt` that has already passed. A channel may have none.

| # | Situation | The player **MUST** |
|:--|:----------|:--------------------|
| 1 | Which entries are on show | take the current release and every entry with no `displayAt`, in the order of `contents` (§3.5.3 of the extension); play no other entry |
| 2 | A channel is opened, or a child is entered | start at the first entry of the current release; when there is none, at the first entry on show (§3.5.4 of the extension) |
| 3 | A new `displayAt` arrives | switch at once to the first entry of the new release (§3.5.4 of the extension), without waiting for the running entry or note to end |
| 4 | Channels are open inside one another | watch the times of every open channel, parent and child. When two arrive at the same moment, the outermost channel's counts, and the switch closes the channels inside it |
| 5 | A live child is entered | before playing it, fetch the latest version or ask the host whether its copy changed, unless it confirmed within the last 5 minutes that its copy is the latest. When the fetch fails, use the last copy that verified, if it has one |
| 6 | A pinned child is entered | compute its hash and skip the entry when it differs from `payloadHash`. A copy whose hash matches needs no new fetch |
| 7 | A child is inside a pinned child | treat it by its own kind: live stays live. A child in place is part of the pinned document |
| 8 | A child is entered again | run it from its start (rule 2) |
| 9 | An entry cannot play | skip it and go on to the next. This covers a fetch that fails with no copy to use, a bad signature, a wrong hash, a version the player does not know (§4), an invalid document, a child with nothing on show, and a work the player hides (§11.3) |
| 10 | A live or pinned child is a document already open above it, or any child is deeper than the player supports | skip it (§5.6) |
| 11 | A whole pass had nothing that could play | in a child channel: have the parent skip the entry. In the channel the viewer opened: go idle (§3.5.5 of the extension), and start again when a new time arrives |
| 12 | The viewer presses Next | act as if the running work had just ended |
| 13 | The player shows a `note` (§3.4 of the extension) | show an entry's note before that entry, each time it is entered; show a channel's note once each time the channel is opened, not again when it repeats |

- **Rule 2.** An entry with no `displayAt` that stands before the current release is therefore not where a channel starts. In the channel the viewer opened it plays when the channel repeats. In a child it does not play while there is a current release, because the pass is over before it is reached.
- **Rule 5.** The 5 minutes spare a player the network each time it moves from one entry to the next. They run from the last fetch or answer from the host, not from the last time the child played. A failed fetch confirms nothing.
- **Rule 11.** While idle, a player **SHOULD** also try again from time to time, since an entry may have been skipped for a network failure.
- **Rule 13.** A note does not use up the `duration` of what it introduces: an entry's note is outside that entry's `duration`, and a channel's note is outside the `duration` of the entry that opened the channel. A child in place has one `note`, which is both. Notes inside a child's pass are part of that pass.

How one entry gives way to the next on the screen is up to the player.

### 5.4 Times in parent and child

The forms of `displayAt`, the clock it is read by, and what a time that names no real date does are in Playlist Extension §3.5.2 and §3.5.5. Nesting adds this:

- A `displayAt` counts only in the `contents` that holds the entry. A time inside a child channel, in place or not, does not change what is on show in its parent, nor the other way round.
- A time without an offset is read by the clock of the display, at every level.

### 5.5 When what is on show changes

When to look again, and which entry plays then, is Playlist Extension §3.5.4: a time arrives, the display wakes from sleep, its clock or time zone changes, or the list changes, here because the player reads a newer version of an open document. The player **MUST** follow its cursor rules, with these additions:

- An entry is the same entry when its `id` is the same within the `contents` that holds it. An entry always has an `id`, so the extension's other ways to tell are not used.
- A running entry that is still on show is started again when its `source`, `channel` or `payloadHash` was changed, added or removed.
- The player starts with the outermost open channel. When the entry running there is a child channel and keeps playing, the player goes on into that child and applies the same rules there, and so on down.
- New `contents` alone do not start a child in place again, though it changes together with the document that holds it: a work that is still on show at every level plays on without a break.

How often a player looks for a newer version of the channel the viewer opened is its own choice.

### 5.6 Levels and loops

- The channel the viewer opened is level 1. A child is one level below its parent. A child in place is a level like any other. A 1.x channel is one level, its playlists included.
- Every player **MUST** have an upper limit on levels, and the limit **MUST** be at least 4. A child deeper than the limit is skipped (rule 10), so a publisher can count on 4 levels and no more.
- Two documents are the same channel when the `id` of the document is the same, whatever address they came from. A live or pinned child whose document is already open above it is a loop, however many children in place lie between them. A chain of channels that all have different `id`s is not a loop by this rule, however long it is; the limit on levels is what ends it.
- A child in place cannot be a loop itself: its `id` is an entry id, and it is never compared with a document's. What it holds can be: a live child inside it that names the document it is written in.

### 5.7 Example

The channel in §2. Episode One holds works A and B; the pinned child, Episode Two, holds work C. A, B and C each have a `duration`. Written in place, Episode One would play the same.

| When (-08:00) | On screen | Rules |
|:--------------|:----------|:------|
| Opened January 1 | intro, repeating | 1, 2 |
| January 2, 09:00 | switches at once to A → B, then repeats: intro → A → B | 3, 1 |
| Opened January 3 | A → B, then repeats: intro → A → B | 1, 2 |
| February 6, 09:00, in the middle of B | stops B, switches at once to C, then repeats: intro → C | 4, 3, 1 |
| The same, but Episode Two has the wrong hash | intro, repeating | 6, 9 |

---

## 6 · Nesting across versions

Each document plays by its own version, and a child in place by the version of the document that holds it. Between a parent and a child only three things happen, whatever the versions are:

| Event | Who decides |
|:------|:------------|
| Start the child | the parent, when it reaches the entry |
| One pass is done | the child, which tells the parent |
| Stop the child midway | the parent, when the entry's `duration` is up or a new time arrives in the parent |

Next, pressed in a child, ends the running work there. When that was the last one, the pass is done.

**A 1.x document as a child** is verified and played inside as in 1.x, `displayAt` scheduling and `dynamicQuery` included. What 1.x does not say is when its pass is done:

| Child | Starts | Pass is done |
|:------|:-------|:-------------|
| 1.x playlist | at the item 1.x starts at (Playlist Extension §3.5.4) | past its last eligible item |
| 1.x channel | at its first playlist | after its last playlist; playlists run in order |

A 1.x item with no duration never ends by itself, as in §5.2, so the advice there applies: set `duration` on the entry.

A 1.x document cannot hold a 2.0 channel.

---

## 7 · Publisher, curators, signatures

### 7.1 Who is who

| Party | Named by | Right |
|:------|:---------|:------|
| Publisher | `publisher`, exactly one, with `key` | owns the channel and every child in place inside it; the only one who may change them |
| Curator | `curators` | none; a credit |
| Feed, institution, agent, licensor | a signature with that `role` | none; a statement by the signer |

`publisher.key` is a DID in any form a `kid` may take in 1.x. A curator's `key` is optional and gives no right.

**The publisher's signature is the one whose `kid` equals `publisher.key`.** They are compared as strings, except that the address in a `did:pkh:eip155` identifier is case-insensitive. The publisher **SHOULD** write `publisher` as its `role`, but a reader **MUST** go by `kid`, never by `role`: anyone can write a role.

### 7.2 What is signed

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

### 7.3 Verifying

A reader **MUST** accept a 2.0 channel only when all of these hold:

1. It is valid under [`schemas/channel_with_extensions.json`](schemas/channel_with_extensions.json), extension fields included, and no entry `id` repeats within one `contents`, at any depth.
2. It has a signature whose `kid` equals `publisher.key`.
3. That signature's `payload_hash` equals the hash computed from the document, and its `sig` verifies with the key `kid` names.

A reader **SHOULD** verify the other signatures too. One that is missing or does not verify does not make the channel invalid; it only means the reader **MUST NOT** rely on what it states.

The signatures do not cover a live or pinned child: each is a document of its own, verified when it is entered. They do cover a child in place, so it is verified with the document and never on its own.

### 7.4 Changing a channel

A new version of a channel is a new signed document with the same `id` and the same `publisher.key`. A feed that holds a channel **MUST** refuse a replacement for that `id` that names another `publisher.key` or lacks that key's signature. A channel that needs another publisher is a new channel, with a new `id`.

---

## 8 · Address on the feed

| Request | Returns |
|:--------|:--------|
| `GET /api/v2/channels` | a page of the feed's 2.0 channels |
| `GET /api/v2/channels/{id}` | the channel document, whole and as signed |
| `GET /api/v2/channels/{slug}` | the same, for a channel that has a `slug` on this feed |

- The list takes `publisher`, `curator`, `limit` and `offset`, and answers `total`, `limit`, `offset` and `channels`, as the 1.x list does (Channel Extension §6.1). Each member of `channels` has `id`, `title`, `publisher` and `created`, and `slug`, `curators` and `coverImage` when the channel has them.
- `/api/v2` serves 2.0 documents only. `/api/v1/*` is unchanged and keeps serving 1.x documents at the addresses they have today.
- A child in place has no address and is not listed on its own. It is served inside the document that holds it.
- A channel does not need a feed. It may live on IPFS or in a file, which is why a feed signature is optional.
- `/api/v2/channels/{id}` serves the latest version, so it suits a live child. A pinned child needs an address that keeps serving its version (§3.3). How a feed offers one is not defined in this draft.

---

## 9 · Compatibility with 1.x

Every document of a published 1.x version (§4) stays valid, byte for byte, and nobody signs one again.

| For a 1.x document | In 2.0 |
|:-------------------|:-------|
| Address | the same |
| Signatures | the same, verified by the 1.x rules |
| Who may change it | the same: a playlist's curator, a channel's publisher |
| Playback, opened on its own | the same |
| `visibility`, `dynamicQuery`, the legacy signature | work as before, inside 1.x documents |

**Reading 1.x as channels.** Software built around 2.0 may show a 1.x document as a channel without converting it. A 1.x playlist reads as a channel that holds works, with no publisher filled in. A 1.x channel reads as a channel that holds live child channels, one for each address in `playlists`. This is a way to show the document, not a new document: a reader **MUST NOT** publish the result, and still verifies and plays by the 1.x rules.

**Moving to 2.0.** A publisher who wants a 1.x document in 2.0 publishes a new channel with a new `id` and signs it. The old document stays at its address.

| 1.x | 2.0 |
|:----|:----|
| playlist, channel | channel |
| playlist item | work |
| `items`, `playlists` | `contents` |
| `version` on a channel | `dpVersion` |
| fields of the Playlist Extension and the Content Rating Extension | the same fields, except `visibility` and `dynamicQuery` |
| a player may ignore `displayAt` | a player schedules by `displayAt` |
| a playlist belongs to its curator | a channel belongs to its publisher |
| a channel names each playlist by address | a channel names a child by address or holds it in place |
| item `id` optional | entry `id` required |
| `slug` required on a channel | `slug` optional |
| feed signature required on a channel | optional |
| `visibility`, `dynamicQuery`, `signature` | none |

**1.x readers and 2.0 documents.** A 1.x reader does not choose rules by version, so a 2.0 document must be one it refuses rather than misplays. Both 1.x schemas require a list that 2.0 does not have, `items` or `playlists`, so a reader that validates refuses every 2.0 channel. A publisher who needs to reach players that have not adopted 2.0 keeps publishing 1.x for them.

---

## 10 · Later work

Nothing implements 2.0 yet. What each part will need:

| Part | Needs |
|:-----|:------|
| Libraries (`dp1-go`, `dp1-js`) | choose rules by exact version (§4); the two 2.0 schemas and the extension schemas they use; the publisher signature; `payloadHash`; entry `id`s unique within each `contents` |
| Feed | `/api/v2/channels`; the replacement rule in §7.4; an address for a fixed version |
| Catalog | store entries of four kinds; follow live children; take in children in place, which have no document of their own; read 1.x and 2.0 side by side |
| Apps and sites | show channels inside channels; open a child from its parent |
| Players, FF1 included | the rules in §5 and §6, `displayAt` scheduling at every level, the 5-minute check of a live child and a limit on levels included; for a player that hides works, the content label at every depth (§11.3); accept the `publisher` role. 2.0 channels are published for a player only once it has these |
| This specification | how a capsule carries live and pinned children; an address for a fixed version on a feed |
| Every later version | its specification says which rules its documents use, and readers are updated before the first such document is published (§4) |
| Extensions | both are drafts, and a draft of the Playlist Extension can gain fields without a new version (its §8.1). 2.0 needs fixed versions of both before it is released, and their text and the registry need to name 2.0 |

---

## 11 · Extensions

This part defines no field. It says which extension fields a 2.0 channel uses, where they go, and what differs from the extensions' own text.

| Extension | Used for |
|:----------|:---------|
| [Playlist Extension](../../extensions/playlists/playlist.md) v0.2.0 | `note`, `displayAt`, `inlineManifest`, `renditions`, `curators`, `summary`, `coverImage`, `links`, `openAt`, `satellites` |
| [Content Rating Extension](../../extensions/content-rating/content-rating.md) v0.1.0 | `contentRating`, `contentReasons` |

- Both are written for 1.x. Where they say *playlist* read *channel*; where they say *playlist item* read *entry*, or *work* for a field only a work has. The core sections they cite are those of 1.2.0, and §7 above replaces 1.2.0 §7.1.
- What they require of a reader, and how strongly, holds here too, except where §11.2 says otherwise.
- The [Channel Extension](../../extensions/channels/channel.md) is for 1.x channels only. What it added is in the core now.

### 11.1 Where each field goes

At every depth, all of them optional:

| Field | Channel document | Child in place | Live or pinned child | Work | Defined in |
|:------|:-----------------|:---------------|:---------------------|:-----|:-----------|
| `note` | yes | yes | yes | yes | Playlist Extension §3.4 |
| `displayAt` | – | yes | yes | yes | Playlist Extension §3.5 |
| `curators`, `summary`, `coverImage`, `links`, `openAt` | yes | yes | – | – | Playlist Extension §3.2, §3.3 |
| `satellites` | yes | refused | – | – | Playlist Extension §3.8 |
| `inlineManifest`, `renditions` | – | refused | refused | yes | Playlist Extension §3.6, §3.9 |
| `contentRating`, `contentReasons` | – | refused | refused | yes | Content Rating Extension §3 |

- **–** means the field has no meaning there, and a reader treats it as any member it does not know (§2).
- `visibility` and `dynamicQuery` stay in the Playlist Extension for 1.x playlists. A 2.0 channel refuses them (§2).

### 11.2 What differs

| The extension says | In a 2.0 channel |
|:-------------------|:-----------------|
| A player that does not understand `displayAt` scheduling ignores `displayAt` (Playlist Extension §3.5.5) | Every player **MUST** schedule by `displayAt`, in each `contents` on its own (§5.3, §5.4) |
| The same item is recognized by `id`, else `source`, else its place (§3.5.4) | By `id` within the `contents` that holds it (§5.5) |
| An item whose `source` changed is reloaded (§3.5.4) | So is one whose `channel` or `payloadHash` changed (§5.5) |
| With nothing eligible the player goes idle (§3.5.5) | In the channel the viewer opened. A child with nothing on show is skipped (§5.3, rules 9 and 11) |
| `satellites[].playlist` is the address of a playlist, which stays a member of `channel.playlists[]` (§3.8) | The member keeps its name, and may also name a 2.0 channel or a 1.x channel. A satellite plays as part of this channel only when `contents` names it too |
| A consumer that does not implement Content Rating accepts its fields unread (Content Rating Extension §4.4) | Its fields are part of the schema every document is checked against (§11.4), so a malformed label makes the document invalid for every reader |

### 11.3 Content rating

Which works a player hides, if any, is its own choice (Content Rating Extension §4.1).

- A work it hides is skipped as an entry that cannot play (rule 9 in §5.3), and its `note` is not shown.
- When nothing in the channel the viewer opened can play because its works are hidden, the player reports `contentBlocked` (Content Rating Extension §4.3).
- A label belongs to one work. A child channel cannot carry one: the publisher labels the works inside it, and a child named by address is labeled in its own document.

### 11.4 Validation

[`schemas/channel_with_extensions.json`](schemas/channel_with_extensions.json) applies `channel.json` and the schemas of both extensions, unmodified, to the document and to every entry at every depth. `channel.json` alone checks the core part only; it does not make a document valid.
