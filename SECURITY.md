# Security Policy

AuthorityKit handles gameplay state that must remain server-authoritative. Security reports are welcome, especially issues involving RemoteEvents, RemoteFunctions, reward duplication, DataStore overwrite risk or client-controlled state.

## Reporting

Open a private security advisory on GitHub when available. If the repository does not have advisories enabled yet, open an issue with a minimal description and avoid posting exploit steps publicly until the maintainer can respond.

## Supported versions

| Version | Supported |
| --- | --- |
| 0.1.x | Yes |

## Security expectations

- Client code is allowed to request actions, not grant rewards.
- Server code validates quest IDs, catalog IDs and rate limits client calls.
- DataStore load failures create volatile profiles and block saving to avoid overwriting real data.
- Pull requests that add remotes must document validation and abuse limits.

## Report template

Please include:

- Affected service or remote.
- Minimal reproduction steps in Roblox Studio.
- Whether the issue requires a malicious client call.
- Expected impact, such as duplicated rewards, data loss or unauthorized inventory changes.
- Suggested mitigation if you already have one.
