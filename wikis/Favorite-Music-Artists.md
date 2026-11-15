# Favorite Music Artists — Owner-Confirmed Memory Register

> **Source of truth:** [ProjectDump](https://github.com/Herbertofury/ProjectDump) · **Incremental registry:** tracks only explicitly supplied favorite musicians. Not an exhaustive list of personal favorites, and not a replacement for [PCX-047 Favorite Artist Worlds](PCX-047-favorite-artist-worlds-database).

## Owner-confirmed favorite: NiNi / Nini Music

- **Stable ID:** `fav.music.nini-music`
- **Favorite status:** **OWNER_CONFIRMED** · **selected:** November 15, 2026.
- **Category:** Musical artist / Taiwanese folk-instrument rock, metal, and electronic fusion.
- **Official site:** https://ninimusic.me/
- **Official media kit:** https://ninimusic.me/media-kit-1
- **Owner-supplied TikTok profile:** https://www.tiktok.com/@ninimusic.me
- **Spotify artist catalogue:** https://open.spotify.com/artist/4iggZUAEXfBeJH9DjKwccm
- **Distinguishing context:** Performs with ruan, liuqin, sanxian and custom DaoYu electric lute alongside modern rock, metal and EDM. Artist identity grounded in official biography; no speculation about personal identity or unsupported recordings.
- **Cross-project directive:** **JetSetCraft MUST ADD NiNi's music to the GENERAL soundtrack**, not the Cumbias gang. See the [JetSetCraft music library](https://github.com/Herbertofury/JetSetCraft/wiki/Music-Library). A specific individual track is not automatically owner-approved merely because it appears in her catalogue.
- **Machine-readable record:** [favorite-music-artists.json](https://github.com/Herbertofury/ProjectDump/blob/main/project-constellation/research/favorite-music-artists.json)

## Separation from PCX-047 production world authority

This is an **explicitly recorded favorite musician**, not a fabricated playable world or production Feature Foundry theme. PCX-047's existing v4.0.1 authority has **five artist-world entries** with verified counts and hashes. Preserve those five entries and their stable IDs unless a later tested migration explicitly adds a sixth artist/world with equivalent metadata. This new favorite is already durably recorded in ProjectDump, regardless of whether a Feature Foundry world is created later.

## Continuation and verification

- [x] User expressly confirmed NiNi as one of their favorite music artists.
- [x] Official site, media kit, TikTok profile, Spotify artist and JetSetCraft general music scope captured.
- [ ] Identify and curate the owner's individually preferred NiNi recordings when specified; retain exact versions and credits.
- [ ] Only if a new playable Favorite Artist World is requested: plan and test an additive authority/workbook/schema/SQLite migration, keeping existing worlds and their identifiers intact.
