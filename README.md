# OpenWrt LEDE x86_64 build

Builds the latest [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede) firmware for x86/64 Generic with GitHub Actions.

- Edit `.config` to add/remove packages (target seed only; `make defconfig` expands it in CI).
- Pushing to `.config` or `.github/workflows/build.yml` starts a build, or run it manually from the Actions tab.
- The firmware is attached to each run as the `openwrt-x86-64` artifact.

> Private repository: builds consume GitHub Actions minutes.
