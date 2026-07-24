# Serentia Focus

The Serentia work-from-home productivity platform: accountability focus sessions with webcam workspaces, team chat and rooms, Pomodoro, analytics, leaderboards and rewards.

**Live app:** https://khethiwe-kobe.github.io/serentia-focus/

- Accounts and all workspace data live in the team's Supabase project, so every browser and device shares one workspace. The key baked into the bundle is the public (anon) key; row-level security protects the data.
- This repository holds only the built, public app bundle (`site/`), deployed by GitHub Pages on every push to `main`.
- Source code lives in the private `Serentia` repository under `platform/`.
