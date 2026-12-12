# DP-1 Profile Specification (v0.1.0)

*One signed, updatable description of a person or organization that any DP-1 document can point to.*

**Profile version:** 0.1.0 (`profileVersion`)  
**Status:** Draft, part of DP-1 core v1.2.0  
**Schema:** [`schemas/profile.json`](schemas/profile.json)  
**Published:** 2026-12-10

---

## 1 · Purpose & Scope

A DP-1 document names people with the **Entity** model (Ref Manifest §4.2): artists, curators, partners, publishers, note authors. The name, portrait, biographies and links are copied into every document that names them. The copies are signed with those documents, so they drift apart and none of them can be corrected without re-signing.

This document defines the **Profile**: a small signed document that describes one person or organization, and an optional `Entity.ref` that points to it.

- Anyone can publish a profile and anyone can read one. No registry, operator or account is involved.
- Where it lives is the publisher's choice: a feed, the publisher's own host, content-addressed storage.
- A profile carries no role. Whether someone is an artist or a curator follows from where a document names them.
- The inline Entity stays valid. It is what a consumer shows when it has no profile.

### 1.1 Place in DP-1

- **Core, beside the Ref Manifest.** The Profile is a core document. The Entity model (`$defs/Entity` in [`schemas/ref-manifest.json`](schemas/ref-manifest.json), prose in [Ref Manifest](ref-manifest.md) §4.2) gains the optional `ref` member that points to one.
- **Transport:** DP-1 §8, narrowed by §4.1
- **Signatures:** the DP-1 §7.1 signature object, over the profile itself (§5)
- **Versioning:** `profileVersion`, independent of `dpVersion` and `refVersion`, as `refVersion` is for the Ref Manifest (§8)

`Entity.ref` is **not** the playlist item's `ref`. An item's `ref` is pinned by `refHash` or a content address, so what it points to cannot change under the signature. A profile is meant to change: `Entity.ref` has no hash, and the profile's own signature protects it instead.

### 1.2 What this document does not define

- Proofs that several wallets belong to one person, including mutual wallet signatures. The format leaves room for them (§5.2).
- Discovery: finding a profile that no document points to.
- A feed API for storing or serving profiles.
- A document-level list of entities.
- How to withdraw a profile.
- How a Tezos wallet signs a profile. DP-1 §7.1 has no `alg` for it, so a subject whose only key is a Tezos wallet cannot sign their own profile yet (§5.3).

---

## 2 · Terminology

| Term | Definition |
|:-----|:-----------|
| **Profile** | A signed JSON document describing one person or organization. |
| **Referring entry** | An Entity, inside a DP-1 document, that carries `ref`. |
| **Referring document** | The signed document whose signature covers the referring entry, directly or by pinning the manifest that holds it. |
| **Subject** | The person or organization a profile describes. |
| **Signer** | The DID in `signatures[].kid` of a signature that verifies. |
| **Trusted publisher** | A signer the consumer has chosen to trust for profiles. How it chooses is its own policy. |

---

## 3 · Profile Document

### 3.1 Example

```json
{
  "profileVersion": "0.1.0",
  "updated": "2026-12-07T00:00:00Z",
  "entity": {
    "name": "Alice Example",
    "key": "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH",
    "location": "City, Country",
    "avatar": { "uri": "https://alice.example.com/avatar.jpg" },
    "biographies": [ { "text": "One paragraph...", "source": "Alice Example" } ],
    "links": [ { "type": "website", "url": "https://alice.example.com" } ]
  },
  "signatures": [
    {
      "alg": "ed25519",
      "kid": "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH",
      "ts": "2026-12-07T00:00:00Z",
      "payload_hash": "sha256:<64 lowercase hex>",
      "role": "subject",
      "sig": "<base64url>"
    }
  ]
}
```

### 3.2 Field reference

| Field | Type | Required | Description |
|:------|:-----|:---------|:------------|
| `profileVersion` | string (SemVer) | **REQUIRED** | Version of this specification the document follows. |
| `updated` | string (RFC 3339 date-time) | **REQUIRED** | When this version of the profile was written. Inside the signed bytes; orders versions (§4.4). |
| `entity` | object (Entity) | **REQUIRED** | The description: the core Entity with `key` required, and without `role` or `ref`, both of which the schema refuses. |
| `signatures` | array of objects | **REQUIRED** | Signature objects shaped as in DP-1 §7.1, with the Profile's own `role` values (§5.1). The legacy `signature` string is not used. |

Inside `entity`, the Ref Manifest §4.2 contracts apply. `key` is the subject's DID: it is what binds the profile to the person it describes, wherever the document is hosted. `id` is meaningful only to a producer and consumers ignore it. `addresses` are the wallets the signer attributes to the subject.

A profile **SHOULD** stay under 64 KB uncompressed.

---

## 4 · Referring to a Profile

### 4.1 `Entity.ref`

`ref` is an optional absolute URI on any Entity.

```json
{
  "name": "Alice Example",
  "key": "did:key:z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH",
  "ref": "https://alice.example.com/profile.json"
}
```

| Scheme | Consumer that resolves profiles | Note |
|:-------|:--------------------------------|:-----|
| `https` | **MUST** support | Updatable in place. |
| `ipfs` | **SHOULD** support | Content-addressed: names one version for good. |
| `ipns` | **SHOULD** support | Updatable. |
| other | **MAY** support | On-chain addressing is left to a later definition. |

An Entity that carries `ref` **MUST** carry `key`, the DID of the subject the profile describes; the schema refuses `ref` without it. A consumer **MUST NOT** follow `ref` on an entry that has no `key`. A person or organization without a key of their own still gets one: the publisher mints it, for instance `did:web:example.com:profiles:alice`, and holds it until the subject takes it over.

A producer that wants updates to reach readers writes an updatable URI. It **SHOULD** still write the inline fields it has. Moving a profile to another host needs only a new `ref` in the documents that point to it, and no new signature on the profile.

Resolving profiles is optional. A consumer that does not, or cannot reach the URI, shows the inline Entity. A failed or rejected profile **MUST NOT** make the referring document invalid or delay playback.

### 4.2 Accepting a profile

A consumer **MUST** accept a fetched profile for a referring entry only when all of these hold:

1. It validates against `schemas/profile.json`.
2. At least one signature verifies (§5.1).
3. **It is about this entry's subject.** The entry's `key` and the profile's `entity.key` are the same DID (compared as in §4.3), whoever signed.
4. **Its signer counts for this entry.** At least one signer is one of those in §4.3.

Otherwise the consumer uses the inline Entity.

The profile is bound to the person, not to the address it was fetched from. Condition 3 stops a host from answering with a profile about someone else, by the same signer or any other, and stops a profile about one subject from being applied to an entry that names another key, for instance when a producer copies one `ref` onto two entries. Condition 4 is why the host is never what makes a profile trustworthy. A host can still choose which of the subject's acceptable profiles it serves, or serve an older one (§4.4).

### 4.3 Whose signature counts

In this order of preference:

1. **The subject.** The signer is the DID in the referring entry's `key`, which condition 3 makes the profile's `entity.key` too.
2. **A trusted publisher.**

Signing the referring document does not, on its own, make a signer count here: a playlist's or channel's signer vouches for what it wrote inline, not for a profile it points to. A consumer that wants that signer's profiles adds it as a trusted publisher.

DIDs are compared as strings, except that the address in a `did:pkh:eip155` identifier is case-insensitive.

A profile signed by its own `entity.key` proves only that the holder of that key wrote it. It does not prove that the holder is the person named: anyone can write any name beside their own key. It is the subject's signature only because the referring entry's `key`, written by that document's signer, ties that key to the person. Where a publisher minted the key, the subject's signature is the publisher's until the subject holds the key.

A profile whose signers are neither **MUST NOT** replace the inline Entity. A consumer **MAY** show it separately, attributed to its signer.

### 4.4 Versions and caching

A consumer **MAY** cache an accepted profile and **SHOULD** fetch it again from time to time; an update needs no change to any referring document.

A host can serve an old version that still verifies. A consumer that holds an accepted profile **SHOULD NOT** replace it with one, for the same subject `key` and signer, whose `updated` is earlier. It **SHOULD** reject a profile whose `updated` is more than five minutes in the future.

### 4.5 Applying an accepted profile

The inline Entity is the offline copy of the profile its `ref` names, as an item's `inlineManifest` ([Playlist Extension](../../extensions/playlists/playlist.md) §3.6) is of its `ref`. Once a profile is fetched and accepted (§4.2), it takes absolute precedence and replaces the inline Entity's description as a whole:

- **Descriptive members** (`name`, `location`, `avatar`, `biographies`, `links`, and any such member added later) come from the profile alone. A member the profile omits is absent; it is not filled in from the inline entry. A consumer never shows a mix of the two. An empty `name` in the profile is shown as Ref Manifest §4.2 says for any empty name, by falling back to the key.
- `role`, `id` and `key` stay as the referring document wrote them.
- `addresses` in the referring document still decide which entry a work is attributed to. The profile's addresses are an additional claim by its signer about the subject's wallets.

A biography keeps its attribution. A consumer **MUST NOT** present a text from one signer or `source` as another's.

A consumer follows `ref` only on entries in the referring document. A `ref` met inside a profile, such as on a link's `authors`, **SHOULD NOT** be followed, so resolution stays one step deep.

### 4.6 Several profiles, and when entries are one person

One person may have several profiles, from different signers. A consumer that has to choose follows the order in §4.3.

A consumer **MAY** treat two entries as one person only when:

- each resolves to an accepted profile signed by the subject, for the same subject DID; or
- each resolves to an accepted profile signed by a trusted publisher, and it is the same document, or both carry the same `entity.key`.

In particular:

- A profile that was not accepted **MUST NOT** be the reason two records are merged.
- A shared wallet address alone **MUST NOT** merge two records, whether it appears inline or in a profile (Ref Manifest §4.2).

---

## 5 · Signatures

### 5.1 Verification

A profile is signed as DP-1 §7.1.1 signs a playlist: JCS (RFC 8785) over the whole document without `signatures`, its SHA-256 as `payload_hash`, and `sig` over that value.

- The public key **MUST** come from the `kid` DID itself or from the consumer's own trust store. It **MUST NOT** come from a key set served by the host of the profile.
- Signatures that do not verify are ignored; they confer nothing.
- `role` is one of `subject`, `publisher`, `institution`, `agent` or `feed`. It describes what the signer says it is. It is not covered by the signature, so a consumer **MUST NOT** grant trust on `role`; §4.3 goes by `kid`.

### 5.2 The subject's signature and later wallet proofs

The subject's signature is an ordinary entry in `signatures` whose `kid` is the DID in `entity.key`. A subject who holds only a wallet uses its `did:pkh` identifier.

Every signature covers the same bytes, so a subject and a publisher can both sign one profile, and a later version of this specification can ask several wallets to sign it, each as proof for its own address, without changing the document's shape.

### 5.3 Tezos wallet signatures (not defined)

This version defines no way to verify a signature by a Tezos wallet, and DP-1 §7.1 lists no `alg` for one. A signature whose `kid` is a `did:pkh:tezos:…` identifier therefore cannot be verified under §5.1 and confers nothing. What a definition would have to cover, recorded here so it is not rediscovered:

- **The identity.** `did:pkh:tezos:NetXdQprcVkpaWU:<address>`, where `tz1…` is an ed25519 key, `tz2…` secp256k1 and `tz3…` P-256.
- **What the wallet signs.** Wallets reached through Beacon, such as Temple and Kukai, do not sign `payload_hash` directly. They wrap a `Tezos Signed Message: …` text as a Micheline-packed payload (`0x05 0x01`, a length, the bytes), hash that with blake2b-256, and sign the hash. A verifier has to rebuild that exact encoding.
- **The public key.** A Tezos address is a hash of the public key, and unlike `eip191` the key cannot be recovered from the signature. A signature object would have to carry the public key (`edpk…`, `sppk…` or `p2pk…`), and a verifier would check that it hashes to the address in `kid` before verifying.

Until this is defined, a person whose only key is a Tezos wallet can still be described by a profile signed by a publisher, but cannot sign one as the subject, and a Tezos wallet cannot prove that it belongs to a person (§1.2).

---

## 6 · Security & Privacy

- Treat a profile as untrusted input. It is data only: no code, no markup.
- Fetching `ref` tells its host that someone is looking. A consumer **MAY** decline to fetch, or fetch through its own cache.
- A published, signed profile is hard to retract: copies keep verifying. Publish about another person only what they would accept, and expect old versions to survive.
- Stripping signatures from a profile needs no key. It can lower the profile's standing under §4.3 but cannot raise it.
- Whoever controls a host controls which acceptable profile of the subject it serves, and can serve an old one or none. It cannot serve a profile about anyone else (§4.2) or one no counted signer wrote.
- A key named in a signed document is that document signer's claim about who the entry is. A document that names someone else's key beside a different person shows that person's profile under its entry; this is the signer's error to answer for, as any inline field is.

---

## 7 · Compliance

A consumer that resolves profiles:

- Resolve `https` references and apply all five conditions of §4.2.
- Fall back to the inline Entity on any failure.
- Merge only as §4.6 allows, never on a shared address.
- Pass the fixtures in `examples/profiles/`: the profiles **MUST** validate; every file under `examples/profiles/rejected/` **MUST** be refused. The signatures in the fixtures are placeholders and exercise the schema only.

---

## 8 · Versioning

`profileVersion` follows SemVer: **major** for a breaking change to the document or to the acceptance rules, **minor** for additive fields or schemes, **patch** for editorial changes. It moves independently of `dpVersion`. While it is below 1.0.0 the document is a draft and may change in place.

Current version: **0.1.0**

---

## 9 · References

- **DP-1 Core Specification:** [spec.md](spec.md)
- **DP-1 Ref Manifest:** [ref-manifest.md](ref-manifest.md)
- **DID Core:** https://www.w3.org/TR/did-core/
- **RFC 8785 (JCS):** https://www.rfc-editor.org/rfc/rfc8785

---

## 10 · Changelog

### v0.1.0 (2026-12-10)

Initial draft in core v1.2.0: the Profile document, `Entity.ref` (Ref Manifest refVersion 1.4.0) with `key` required beside it, the acceptance and precedence rules, and fixtures.
