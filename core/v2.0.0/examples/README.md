# Channel examples

Documents for [`../schemas/channel_with_extensions.json`](../schemas/channel_with_extensions.json), described in [`../spec.md`](../spec.md). Nothing here is normative.

| File | Shows |
|:-----|:------|
| `works-only.json` | Episode One: works A and B |
| `child-channels-only.json` | child channels by address only, each with its `displayAt` |
| `mixed.json` | a work and a child channel by address |
| `holds-1x-playlist.json` | a 1.x playlist as a child channel |
| `child-in-place.json` | a child channel written in place, holding another one that holds a work and a child by address |
| `same-work-twice.json` | two child channels in place that hold the same work under the same `id` |
| `rated-works.json` | content labels: `general`, `mature` inside a child in place, and none |
| `rejected/*.json` | channels that are not valid |

CI checks that this schema, which covers the core part and both extensions, accepts the files here and refuses every file in `rejected/`.

- Each rejected file changes one thing and is named after the change. It starts from `mixed.json`, except the files named `in-place-*` (from `child-in-place.json`), and `display-at-date-only.json` and `satellite-without-playlist.json` (from `child-channels-only.json`). It is signed again after the change, so its signatures verify and its shape is the only thing wrong.
- An entry `id` that repeats within one `contents` is invalid too (spec §6.3), but a schema cannot refuse it. No file here shows it and CI does not check it.
- The signatures are real, made with throwaway keys that are not kept in this repository.
- The `example.com` addresses serve nothing.
