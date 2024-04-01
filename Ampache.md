The Music app contains an Ampache compatible server. Below, you can find a list of API clients which have been tested to be compatible with it. Feel free to supplement the list if you know any more working clients. For any incompatible clients, you may report an [issue](https://github.com/owncloud/music/issues) and it's possible that the compatibility may be fixed.

The following Ampache client applications have been tested to be compatible with the Music app v1.9.0:

- [Ample](https://github.com/mitchray/ample) (Web browser) (*)
- [Foam](https://github.com/Andrew-McGee/foam) (Web browser) (**)
- [Amproid](https://play.google.com/store/apps/details?id=com.pppphun.amproid&hl=en_GB) (Android) (***)
- [Kodi](https://kodi.tv/) with the [Ampache plugin](https://github.com/ampache/ampache-xbmc-plugin) (multi-platform, tested on Windows 10)
- [SubMusic](https://apps.garmin.com/en-US/apps/600bd75f-6ccf-4ca5-bc7a-0a4fcfdcf794) (Garmin watch) (****)

(*) Requires Music v1.9.0 or newer. Many features of Ample do not work with SQLite as DB back-end; this might be solvable by [installing the REGEXP support to your DB](https://stackoverflow.com/a/8338515) but it's not known how to do that on ownCloud/Nextcloud.

(**) Requires Music v1.9.0 or newer. When checked 2023-10-14, the latest Foam release v0.6.2-beta had a [bug](https://github.com/Andrew-McGee/foam/issues/14) breaking the compatibility but it was fixed in the main branch

(***) Requires Music v0.17.0 or newer.

(****) The app can use both Ampache and Subsonic APIs. Ampache is recommended but it doesn't work on Music app versions older than 0.15.1.

The following client applications have been earlier tested to be compatible but seem to be no longer maintained. Most of these will not work on up-to-date OS/platform versions and the rest can't be recommended, either:

- [Amdroid](https://f-droid.org/en/packages/com.sound.ampache/) (Android)
- [Just Player](https://apkpure.com/just-player/jp.co.kayo.android.localplayer) (Android)
- [PatchyAmp](https://play.google.com/store/apps/details?id=com.antlersoft.patchyamp&hl=en&gl=US) (Android)
- [Power Ampache](https://f-droid.org/en/packages/com.antoniotari.reactiveampacheapp/) (Android)
- [Tomahawk](https://github.com/tomahawk-player/tomahawk) with the Ampache plugin (abandoned, multi-platform, tested on Windows 10)
- [AMPlayer](https://chrome.google.com/webstore/detail/amplayer/fgmlgjpjedpnhbbpahgcknnjkhlbjhgp) (Chrome plugin, no longer works on recent Chrome versions)

HISTORICAL NOTE: The Ampache API doesn't work on Nextcloud versions 20.0.0 - 20.0.4 because of the issue https://github.com/nextcloud/server/issues/23544.
