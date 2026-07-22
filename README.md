# No Bilibili Portrait（禁止竖屏）

Force Bilibili portrait videos into the traditional landscape player. 强制哔哩哔哩竖屏视频用横屏播放器播放。

Source: [zombie12138/no-bili-portrait](https://github.com/zombie12138/no-bili-portrait)

Fork of [WankkoRee/Portrait2Landscape](https://github.com/WankkoRee/Portrait2Landscape), adapted for Bilibili 8.x.

Hooks `RouteRequest.Builder` to rewrite `bilibili://story/` → `bilibili://video/`, forcing portrait videos into the traditional landscape player. Tested on 8.60.0 and 8.97.0.

## Install

1. Download APK from Releases
2. Enable in LSPosed, scoped to `tv.danmaku.bili`
3. Force-stop Bilibili
4. Tap any portrait video — it now opens in the traditional landscape player

