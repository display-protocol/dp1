# Channel examples

Documents for [`../schemas/channel_with_extensions.json`](../schemas/channel_with_extensions.json), described in [`../spec.md`](../spec.md). Nothing here is normative.

| File | Shows |
|:-----|:------|
| `works-only.json` | Episode One: works A and B |
| `child-channels-only.json` | child channels only, both live |
| `mixed.json` | a work and a live child channel |
| `with-pin.json` | the channel of spec §2 and §5.7: a work, a live child, a pinned child |
| `pinned-child.json` | Episode Two: work C. The document `with-pin.json` pins |
| `holds-1x-playlist.json` | a 1.x playlist as a child channel |
| `child-in-place.json` | a child channel written in place, holding another one that holds a work and a live child |
| `same-work-twice.json` | two child channels in place that hold the same work under the same `id` |
| `rated-works.json` | content labels: `general`, `mature` inside a child in place, and none |
| `rejected/*.json` | channels that **MUST** be refused |

Which kind of child channel to use:

| Kind | Use it when | Example |
|:-----|:------------|:--------|
| By address, live | the usual choice: the parent stays small and follows the child's updates (spec §5.3, rule 5) | `child-channels-only.json`, `mixed.json` |
| By address, pinned | the parent must keep showing one exact version | `with-pin.json` |
| In place | the child is small and has no document of its own | `child-in-place.json` |

By address is preferred; spec §3.2 says why. Both ways are valid.

CI checks that this schema, which covers the core part and both extensions, accepts the files here and refuses every file in `rejected/`.

- Each rejected file changes one thing and is named after the change. It starts from `mixed.json`, except the files named `in-place-*` (from `child-in-place.json`), `payload-hash-malformed.json` and `display-at-date-only.json` (from `with-pin.json`), and `satellite-without-playlist.json` (from `child-channels-only.json`). It is signed again after the change, so its signatures verify and its shape is the only thing wrong.
- An entry `id` that repeats within one `contents` is invalid too (spec §7.3), but a schema cannot refuse it. No file here shows it and CI does not check it.
- The signatures are real, made with throwaway keys that are not kept in this repository.
- `payloadHash` in `with-pin.json` is the hash of `pinned-child.json`, and its `ipfs://` address is the CID of that file. Editing `pinned-child.json` changes both.
- The `example.com` addresses serve nothing.
