# Collab Editor

A real-time collaborative editor: several people edit one document at once, also offline, and every copy ends up the same.

**Status:** in progress. Design phase; nothing to install yet. Follow along in the commits.

## Approach

It uses a CRDT (Conflict-free Replicated Data Type), the technique behind multiplayer editing in tools like Figma. [Yjs](https://github.com/yjs/yjs) is the standard library for editors; this project pairs it with a self-hosted [Hocuspocus](https://github.com/ueberdosis/hocuspocus) server and the [Tiptap](https://tiptap.dev/) editor. What it adds is measured behaviour, not just a demo:

- **Offline-first:** edits saved in IndexedDB and merged on reconnect.
- **Version history** with named snapshots, and **comments** that survive concurrent edits.
- **A load test:** many simulated clients typing at once, with sync latency and server memory reported.

## Planned stack

Next.js, TypeScript, Yjs, Hocuspocus, Tiptap, PostgreSQL.

## Roadmap

- [ ] Design doc and decision records (`docs/`): CRDT vs OT, why Yjs
- [ ] Editor with live cursors and presence
- [ ] Offline edits and reconnect merge
- [ ] Postgres persistence, version history and restore
- [ ] Anchored comments; per-document permissions
- [ ] Convergence tests and a load test
- [ ] Live demo
- [ ] Architecture, flows and trade-offs docs

## Contributing

Ideas and issues are welcome. Open an issue to discuss before a large pull request.

## License

MIT
