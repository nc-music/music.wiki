The Music app contains an Ampache compatible server. However, it does not function with all the client applications which are advertised to be compatible with Ampache. This may be because of errors in the clients or because the Music app may implement different version of the Ampache interface than what is expected by a specific client. Furthermore, the Music app does not implement the whole Ampache interface but only a large subset of it.

NOTE: Ampache doesn't work on Nextcloud versions 20.0.0 - 20.0.4 because of the issue https://github.com/nextcloud/server/issues/23544. If you are using NC 20, be sure to update to 20.0.5 or newer before setting up the Ampache connection.

The following Ampache client applications have been tested to be compatible with the Music app v1.3.1:

- [Power Ampache](https://f-droid.org/en/packages/com.antoniotari.reactiveampacheapp/) (Android) (*)
- [Just Player](https://apkpure.com/just-player/jp.co.kayo.android.localplayer) (Android)
- [Amdroid](https://f-droid.org/en/packages/com.sound.ampache/) (Android) (*)
- [Amproid](https://play.google.com/store/apps/details?id=com.pppphun.amproid&hl=en_GB) (Android) (**)
- [Ampache Album Player](https://play.google.com/store/apps/details?id=com.stemaker.ampachealbumplayer) (Android) (***)
- [PatchyAmp](https://play.google.com/store/apps/details?id=com.antlersoft.patchyamp&hl=en&gl=US) (Android)
- [Kodi](https://kodi.tv/) with the [Ampache plugin](https://github.com/ampache/ampache-xbmc-plugin) (multi-platform, tested on Windows 10)
- [Tomahawk](https://github.com/tomahawk-player/tomahawk) with the Ampache plugin (abandoned, multi-platform, tested on Windows 10)
- [AMPlayer](https://chrome.google.com/webstore/detail/amplayer/fgmlgjpjedpnhbbpahgcknnjkhlbjhgp) (Chrome plugin)
- [SubMusic](https://apps.garmin.com/en-US/apps/600bd75f-6ccf-4ca5-bc7a-0a4fcfdcf794) (Garmin watch) (****)

(*) Power Ampache and Amdroid have been reported to not work on Android 10

(**) Requires Music v0.17.0 or newer.

(***) Requires Music v1.3.1 or newer.

(****) The app can use both Ampache and Subsonic APIs. Ampache is recommended but it doesn't work on Music app versions older than 0.15.1.

### Setting up

[Here](https://ownyourbits.com/2018/08/28/stream-you-music-with-nextcloud-music-and-power-ampache/) you can find a step-by-step guide for setting up the connection between the Music app and Power Ampache by @nachoparker.