# SmartPiece Site Agent Notes

## Product Focus

- This repo is the static public site for `smartpiece.mesikalabs.com`.
- Keep this repo website-only. Do not modify the SmartPiece Godot runtime, Unity backup, Phaser archive, source art, or generated game assets from this site repo.
- Use `/Users/eliranmesika/Repos/SmartPiece/AGENTS.md` as the source of truth for runtime status. Godot 4 under `godot-smartpiece/` is the current gameplay runtime.
- Unity under `unity-funstudy/` and Phaser under `legacy/phaser-web/` are historical/reference surfaces only.
- SmartPiece is in development. Do not claim App Store, Google Play, TestFlight, or public release availability unless verified in the app repo and store state.

## MesikaLabs Contact Points

- General support: `support@mesikalabs.com`
- SmartPiece support: `smartpiece@mesikalabs.com`
- Privacy: `privacy@mesikalabs.com`
- Billing: `billing@mesikalabs.com`
- Legal: `legal@mesikalabs.com`

## Design And Content Rules

- Follow `DESIGN.md` for the public-site visual system.
- Preserve SmartPiece original canon: The Great Shattering, Fog of Forgetting, Sea of Curiosity, Shards of Wisdom, Smart Piece, Calum, Lyra, Ben Bard, MK-0, and the first learning islands.
- Do not drift into direct `One Piece` imitation. Pirate-adventure energy is correct; copied franchise identity is not.
- Keep screenshots inspectable and unblurred. They are Godot runtime proof, not generic decoration.
- Runtime text stays in the game. Do not imply the public site owns gameplay localization, question logic, or progression data.

## Validation

- Local smoke test: `python3 -m http.server 8095 --bind 127.0.0.1`
- Check `/`, `/support/`, `/privacy/`, `/terms/`, `/robots.txt`, `/sitemap.xml`, `/llms.txt`, and screenshot assets.
- Verify the site remains static HTML/CSS only and all internal links resolve.
