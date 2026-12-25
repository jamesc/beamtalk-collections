# Changelog

## 0.1.6

It works on Beamtalk 0.9.0 and 0.10.0, so it sets no `min-beamtalk`.

- `Json generate:` writes a `SortedMap` as a JSON object, like a core `Dictionary` with the same bindings. With Beamtalk 0.10.0 it would otherwise be an array of the values, without the keys. The members of a JSON object have no order, so the key order is not kept.

## 0.1.5

Patch release. Builds with the current Beamtalk toolchain under `--warnings-as-errors`: an `@expect type` on `SortedMap class>>withAll:` that the type checker no longer needs was removed, and the sources were reformatted with the width-100 layout. No API or behaviour change.
