# droidian-pdx206 package repository

A pdx206-focused Debian repository built with the bot account from CI releases.

## Sources

`package_repos` currently contains:

- `archie-partner-bot/wlroots` — pdx206 M0–M5 wlroots (arm64 deb release)
- `archie-partner-bot/libhybris` — self-calibrating gralloc helper
- `archie-partner-bot/debian-mesa` — pdx206 Mesa WSI patches (latest droidian base)
- `archie-partner-bot/kernel_sony_sm8250` — latest ArchieMeng droidian base + pdx206 configs/dts
- `ArchieMeng/adaptation-sony-pdx206`, `ArchieMeng/box64`

## Published repository

Pages: <https://archie-partner-bot.github.io/droidian-pdx206/>

The CI workflow (`.github/workflows/generate.yml`) downloads `*.deb` assets from the
latest release of each source, signs the repository with `SIGNING_KEY`, and deploys it
via GitHub Pages.

## Add to apt

```sh
curl -fsSL https://archie-partner-bot.github.io/droidian-pdx206/gpg.key \
  -o /usr/share/keyrings/droidian-pdx206.gpg
echo 'deb [signed-by=/usr/share/keyrings/droidian-pdx206.gpg] https://archie-partner-bot.github.io/droidian-pdx206/ trixie main' \
  > /etc/apt/sources.list.d/droidian-pdx206.list
echo 'Package: *\nPin: origin archie-partner-bot.github.io\nPin-Priority: 1100' \
  > /etc/apt/preferences.d/droidian-pdx206
apt update
```

The repository publishes `gpg.key` at the Pages root; use it for apt.

## Scope warning

This channel intentionally replaces Droidian's wlroots/Mesa/libhybris/kernel with pdx206
builds. Do not enable it on non-pdx206 devices without reviewing the version shadowing.
