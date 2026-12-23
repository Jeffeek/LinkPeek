# LinkPeek

[![CI](https://github.com/Jeffeek/LinkPeek/actions/workflows/ci.yml/badge.svg)](https://github.com/Jeffeek/LinkPeek/actions/workflows/ci.yml)
[![CodeQL](https://github.com/Jeffeek/LinkPeek/actions/workflows/codeql.yml/badge.svg)](https://github.com/Jeffeek/LinkPeek/actions/workflows/codeql.yml)
[![codecov](https://codecov.io/gh/Jeffeek/LinkPeek/branch/main/graph/badge.svg)](https://codecov.io/gh/Jeffeek/LinkPeek)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/Jeffeek/LinkPeek/badge)](https://securityscorecards.dev/viewer/?uri=github.com/Jeffeek/LinkPeek)
[![NuGet](https://img.shields.io/nuget/v/LinkPeek.svg)](https://www.nuget.org/packages/LinkPeek)
[![NuGet downloads](https://img.shields.io/nuget/dt/LinkPeek.svg)](https://www.nuget.org/packages/LinkPeek)
[![.NET 10 | 11](https://img.shields.io/badge/.NET-10%20%7C%2011-512BD4.svg)](https://dotnet.microsoft.com/download/dotnet)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

LinkPeek extracts page metadata from HTML you have already fetched: OpenGraph, Twitter/X cards, JSON-LD (schema.org), microformats2, oEmbed discovery, RSS/Atom feed autodiscovery and favicons, with a strongly typed result model and sensible fallback chains for title, description and image.

Extraction only: LinkPeek never makes network requests. You bring your own HTTP client, so proxy, retry, caching, redirect and SSRF policy stay under your control. Built on [AngleSharp](https://anglesharp.github.io/) and Native AOT friendly.

## Status

Early development. The API is not yet published.

## Building from source

Requires the .NET SDK pinned in `global.json` (11.0.100 or later).

```bash
dotnet build LinkPeek.slnx -c Release
dotnet test LinkPeek.slnx -c Release
```

## License

[MIT](LICENSE)
