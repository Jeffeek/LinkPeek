# Security Policy

## Supported versions

Security fixes go to the latest minor release line. Older lines and prereleases do not get fixes; upgrade to the latest release instead.

| Version | Supported |
|---|---|
| latest 0.x | Yes |
| prereleases | No |

## Reporting a vulnerability

Please do not open a public issue, discussion or pull request for a security problem.

Report it privately through GitHub: [open a draft security advisory](https://github.com/Jeffeek/LinkPeek/security/advisories/new) (Security tab, then **Report a vulnerability**).

Please include:

- the LinkPeek version, .NET version and operating system;
- the input that triggers the problem (minimal HTML snippet, if possible);
- what you observed (crash, hang, unbounded memory, wrong extraction, unexpected network access);
- any known impact.

You can expect an acknowledgement within 7 days. Once the problem is confirmed, a fix is released as a patch version and a GitHub security advisory is published, crediting you unless you prefer otherwise. Please keep the details private until the advisory is out.

## Scope

LinkPeek parses untrusted HTML and does not perform network requests itself. These count as vulnerabilities:

- Any HTML input that crashes the parser or throws anything other than the documented exceptions.
- An input that makes extraction loop forever or allocate without bound.
- Resolving external entities, fetching remote resources, or reading local files from an input document.
- Anything in the build or release pipeline that could put tampered code into the published NuGet package.

These are documented limitations, not vulnerabilities:

- HTML that is slow to parse because of its size or nesting depth. Cost proportional to the input is expected.
- Incorrect or missing metadata for malformed markup; extraction is best-effort.
