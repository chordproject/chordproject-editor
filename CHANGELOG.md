# Changelog

## 1.1.4

### Changed

- Removed the `engines.node` constraint from the package manifest: the editor is browser code with no Node.js-specific runtime APIs, so the Node.js 20.19.0+ requirement only applies to developing and building this repository and is now documented in the README.
- Documented that `@chordproject/parser` stays a peer dependency (`^1.0.0`, which includes 1.2.x) so the editor and the host application share a single parser instance; it remains a devDependency for local builds and tests only.
