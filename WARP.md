# WARP (RDCP-Specific Development Rules)

This page mirrors the repository’s WARP.md and provides development rules specific to the RDCP SDK.

- Canonical source: https://github.com/mojoatomic/rdcp/blob/main/WARP.md

Key highlights:
- Strict TypeScript usage across SDK source (no `any` types)
- Protocol compliance: implement exact RDCP v1.0 endpoint and response formats
- Auth levels: basic, standard (JWT), enterprise (mTLS + optional token)
- File length constraints per file type
- Testing patterns and coverage expectations
- Minimal viable fixes and anti-overengineering guidance

For the complete content, see the canonical source above.
