# Maintenance notes

Temporary workarounds in the workspace tooling. Each one says what it breaks and when to remove it.

## `tar` override (temporary)

**Added:** 2026-12 (library version 21.1.2).

**What:** the root `package.json` forces `tar` 8 on `@angular/cli` and requires Node 22.12 or later:

```json
"engines": { "node": ">=22.12.0" },
"overrides": {
  "@angular/cli": {
    "tar": "^8.0.5"
  }
}
```

**Why:** `@angular/cli` 21 pulls `tar` 7 through `pacote` and `node-gyp`. Every `tar` 7 release up to 7.5.24 has
high-severity advisories (symlink escapes on extraction, deadlocks), and the fixes only exist in `tar` 8. This is a
development dependency only: it is not part of the published library.

**What it breaks:**

- `ng add` and `ng update` fail. `pacote` uses the `tar` 7 API, and with `tar` 8 package extraction throws
  `this.dest.on is not a function`.
- The workspace no longer runs on Node 20. `tar` 8 needs Node 22 or later, and `engines` declares it.
- `ng build` and `npm run build` keep working, because they do not use `tar`.

**To run `ng add` or `ng update` in the meantime:** remove the `tar` line from the override and the `engines` field,
run `npm install`, run the command, then put both back and run `npm install` again.

**When to remove it:** when the workspace moves to Angular 22, whose `@angular/cli` no longer depends on `pacote`, or
when a `pacote` release accepts `tar` 8. Then remove the `tar` override and the `engines` field, run `npm install` and
check that `npm audit` stays clean.
