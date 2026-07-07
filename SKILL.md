---
name: npm-browser-publish
description: Publish npm packages from a local checkout when the user may need browser-based npm authentication, WebAuthn, passkeys, hardware keys, or 2FA. Use when Codex is asked to publish, release, or verify an npm package and especially when npm returns EOTP, asks for a one-time password, or the user says their npm 2FA is handled through a browser key or passkey.
---

# NPM Browser Publish

Use this workflow to publish an npm package without incorrectly forcing the user into token or OTP setup when browser-based npm authentication is available.

## Workflow

1. Inspect package state before publishing:

```bash
git status -sb
npm whoami
npm test
npm run build
npm pack --dry-run
```

If `npm whoami` fails, run `npm login --auth-type=web` and let the user complete the browser authentication.

2. Check publish-critical metadata:

```bash
npm pkg get name version bin files type
```

For CLI packages, verify each `bin` entry points to a built file that exists and is executable in the packed artifact. If a packed CLI fails with `permission denied`, ensure the build or release process sets the executable bit before publishing.

3. Publish public packages with normal browser-capable npm auth:

```bash
npm publish --access public
```

If publish fails with `EOTP`, or if the user says they use WebAuthn, passkey, browser-key, or hardware-key 2FA, retry before asking for an OTP or token:

```bash
npm publish --access public --auth-type=web
```

Keep the terminal session open while npm prints the browser-auth URL, then continue after the user completes authentication in the browser.

4. Verify the published package:

```bash
npm view <package-name> version
npm view <package-name>@<version> dist.tarball
```

For CLI packages, install the exact published version in a clean location or globally only if appropriate, then run the binary help command:

```bash
npm install -g <package-name>@<version>
<bin-name> --help
```

5. Only suggest an npm token when browser auth fails, the user explicitly wants CI automation, or trusted publishing is not available for the release environment.

## Failure Handling

- If `npm publish` says the version already exists, do not republish the same version. Bump intentionally or stop and report that the version is already published.
- If tests or build fail, fix those before publishing unless the user explicitly asks to publish despite the failure.
- If the package is scoped and intended to be public, keep `--access public`.
- If the package contains generated build output, verify `npm pack --dry-run` includes it before publishing.
- If GitHub release work is also requested, finish npm verification first, then handle GitHub tagging or release publishing separately.
