# Open-Source Contributions

Selected upstream contributions across Rust and systems repositories.

## `horizon-rust/horizon` (Rust · Vanilla 26.3 Parity & Worldgen)

- **Spectator Copper Chest Parity (`#21050` / GitLab `!21050` — Fixes `#20833`):** Updated `Game::spectator_open_menu` in `crates/horizon-client/src/game/world/storage.rs` to use `is_chest_block`, added partner-half pending loot checks, and added unit tests for copper chest opening and chest block variants. Merged on GitLab into `main` on December 7, 2026 (`ed74b088`), while the mirrored GitHub PR shows as closed after repository migration.
- **Dead Creative Player Drop & Parity Harness (`#21303` — Fixes `#21188`):** Allowed negative-slot `SetCreativeModeSlot` drops for dead creative guests, extended `LocatorBarClient.java` (`creative-drop`, `ClientboundSwingAnimationPacket`, `removedSeen`), and added `tools/test_dead_player_packets_parity.py`. Spun off broader lifecycle gaps into `#23284` and closed as superseded after `#23336` (`efebba6`).
- **Dead-Player Lifecycle Parity (`#23631` / `#23284`):** Aligned dead-player removal timing, post-removal arm swings, and drop spawn placement with Vanilla 26.3.
- **Structure Placement Rotation & Facing (`#20985`, `#20963`):** Fixed missing `Rotation` tag handling (`#20896`) and hanging entity / painting facing order (`#20881`) during structure placement.

Links:
- [GitHub PRs by @SushantKhatriDev](https://github.com/horizon-rust/horizon/pulls?q=is%3Apr+author%3ASushantKhatriDev)
- [GitHub Commits by @SushantKhatriDev](https://github.com/horizon-rust/horizon/commits?author=SushantKhatriDev)
- [GitLab Merge Request !21050 Commits](https://gitlab.com/horizon-rust/horizon/-/merge_requests/21050/commits)

## `storytold/lightcraft` (Rust · Performance)

- **Catalog Sorting Optimization (`#5074`):** Precomputed lowercase sort keys when sorting catalog entries by file name (`perf(catalog): precompute lowercase key when sorting by file name`).

Links:
- [GitHub PRs by @SushantKhatriDev](https://github.com/storytold/lightcraft/pulls?q=is%3Apr+author%3ASushantKhatriDev)
- [GitHub Commits by @SushantKhatriDev](https://github.com/storytold/lightcraft/commits?author=SushantKhatriDev)
