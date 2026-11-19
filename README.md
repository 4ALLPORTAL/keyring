# 4ALLPORTAL Keyring

Public keys for verifying software published by 4ALLPORTAL.

The container images we release are signed with [cosign](https://github.com/sigstore/cosign).
With the keys in this repository you can check that an image was built by our release pipeline and
has not been changed since.

## Keys

| Status   | Key                                            | In use since |
|----------|------------------------------------------------|--------------|
| `active` | [`cosign-2026.pub`](publickey/cosign-2026.pub) | 2026-11-18   |

| Status    | Meaning                                                                      |
|-----------|------------------------------------------------------------------------------|
| `active`  | Releases are signed with this key.                                           |
| `retired` | Older releases carry a signature of this key; new releases no longer do.     |
| `revoked` | Do not trust this key any more. Remove it wherever you have configured it.   |

Key files are in [`publickey/`](publickey/). The year the key was created is part of the file name.

## Verify an image

```bash
cosign verify \
  --key https://raw.githubusercontent.com/4ALLPORTAL/keyring/main/publickey/<key file> \
  --insecure-ignore-tlog=true \
  <registry>/<repository>@sha256:<digest>
```

Our signatures are not recorded in the public transparency log, which is why cosign needs
`--insecure-ignore-tlog=true`. The signature itself is still checked against the key.

For an installation without internet access, download the key file once and pass its path to
`--key`.

## When a key is replaced

- The new key is added here next to the old one.
- For a transition period, releases are signed with both keys. Add the new key with your next
  regular upgrade; until then the old one keeps working.
- A revoked key is the exception. It is marked `revoked` in the table above and must be removed
  at once.

The Git history of this repository is the record of every key change.
