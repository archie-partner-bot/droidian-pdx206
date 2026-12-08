# pdx206 graphics/kernel build sources

`package_repos` includes:
- `archie-partner-bot/wlroots` — pdx206 M0–M5 build (release `pdx206-m5-20261030`).
- `archie-partner-bot/kernel_sony_sm8250` — latest ArchieMeng droidian base plus
  pdx206 configs/dts; CI release `pdx206-kernel-1` (kernel 4.19-325).
- `ArchieMeng/debian-mesa`, `ArchieMeng/adaptation-sony-pdx206`, `ArchieMeng/box64`
  remain as existing package sources.

Pending:
- `archie-partner-bot/libhybris`: CI workflow added, waiting for its first release deb.
- `archie-partner-bot/debian-mesa`: CI workflow added, waiting for the arm64 Mesa build.
- Do not add those two until their releases contain `.deb` assets; the repository
  workflow downloads all `*.deb` from each repo's latest release.
- The wlroots deb version `0.17.4-1` sorts above Droidian's `0.17.4-1~git…`;
  this channel intentionally replaces Droidian wlroots for pdx206. Keep the scope
  pdx206-only until broader testing.

- `archie-partner-bot/libhybris` added after CI release `pdx206-libhybris-3` produced arm64 debs.

- Replaced original `ArchieMeng/kernel_sony_sm8250` and `ArchieMeng/debian-mesa`
  entries with the bot CI releases so the channel serves the pdx206-modified stack:
  wlroots, libhybris, Mesa, kernel, plus adaptation/box64.
