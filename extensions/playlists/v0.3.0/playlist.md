# DP-1 Playlist Extension (v0.3.0, draft)

*The Playlist Extension for DP-1 2.0 channels.*

**Status:** Draft. Not released; anything here may still change.
**DP-1 compatibility:** [v2.0.0](../../../core/v2.0.0/spec.md) (draft). For 1.x documents the version is [v0.2.0](../playlist.md), which does not change.
**Schema:** [`schema.json`](schema.json)

---

## 1 · What this version is

This version says only what differs from v0.2.0. Every other field is defined by the text of [v0.2.0](../playlist.md), read as [the 2.0 specification](../../../core/v2.0.0/spec.md) §8 says.

| Field | In v0.3.0 |
|:------|:----------|
| `note`, `displayAt`, `inlineManifest`, `renditions`, `curators`, `summary`, `coverImage`, `links`, `openAt` | as in v0.2.0 |
| `satellites` | each member names its channel by `channel`, not `playlist` (§2) |
| `visibility`, `dynamicQuery` | not in this version; a 2.0 channel refuses them |

---

## 2 · Satellites

A channel document **MAY** carry `satellites`: smaller channels published around this one, such as a burn record or a set of mementos.

```json
"satellites": [
  {
    "channel": "https://example.com/channels/season-one-mementos.json",
    "kind": "mementos",
    "title": "Mementos"
  }
]
```

| Field | Type | Required | Meaning |
|:------|:-----|:---------|:--------|
| `channel` | string (URI) | **REQUIRED** | Absolute URI of the satellite: a 2.0 channel, a 1.x channel or a 1.x playlist. |
| `kind` | string | **REQUIRED** | As in v0.2.0 §3.8. |
| `title`, `note` | string | OPTIONAL | As in v0.2.0 §3.8. |

- A satellite is a section of the channel that names it, not an entry of it: only `contents` says what the channel holds.
- A satellite is a document of its own. It does not name the channel it belongs to.
- This section replaces v0.2.0 §3.8, except where the table refers to it. What §3.8 says about `channel.playlists[]` has no counterpart, since a 2.0 channel has no such list.
