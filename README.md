# Arc for atomd

[简体中文](README.zh-CN.md)

Arc-style: a frosted violet window with the page and panes as rounded cards floating on it.

![Arc, light](previews/light.png)

![Arc, dark](previews/dark.png)

## Install

In atomd, open **Settings → Community plugins**, find **Arc theme** and choose **Install**. Then pick **Arc** under **Settings → Appearance → Theme**. It follows the system's light and dark mode.

A theme only changes colours and the window frame (sidebar, tab bar, page cards). It runs no code and asks for no permissions.

## Manual installation

1. Download `plugin.nshpkg` from [Releases](https://github.com/ryzencool/atomd-theme-arc/releases/latest).
2. In **Settings → Community plugins**, turn on **Developer mode** and install the file.

## Make your own

Copy this repository, change `themes/arc.json` (the keys are in the [theming guide](https://atomd.ai/docs/dev/theming)), and give the plugin its own `id` in `manifest.json` and `nsh.json`.

## License

MIT
