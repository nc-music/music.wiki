The Music app has supported also the Subsonic interface starting from version 0.11.0, and the support has gradually improved in the next versions. There are many Subsonic compatible client applications but not all of them work with the Music app or at all. 

If the client app offers an option to use token/salt authentication, it should be disabled. Or if the option mentions "plain text authentication" or "legacy authentication", then it should be enabled. The option may also be called something like "LDAP support" in which case it should be enabled (Nextcloud Music does not support token/salt authentication and neither does the original Subsonic server in case LDAP is being used).

This is a list of Subsonic clients which have been tested to be compatible with the recent versions of the Music app:
- [Subsonic Music Streamer](https://play.google.com/store/apps/details?id=net.sourceforge.subsonic.androidapp&hl=en) (Android)
- [DSub](https://f-droid.org/en/packages/github.daneren2005.dsub/) (Android) [1]
- [DSub2000](https://f-droid.org/en/packages/github.paroj.dsub2000/) (Android, actively maintained fork of DSub)
- [Audinaut](https://f-droid.org/packages/net.nullsum.audinaut/) (Android) [2]
- [Ultrasonic](https://f-droid.org/en/packages/org.moire.ultrasonic/) (Android) [3]
- [Substreamer](https://play.google.com/store/apps/details?id=com.ghenry22.substream2) (Android) [4]
- [Airsonic Player](https://play.google.com/store/apps/details?id=net.volcanomobile.airsonicplayer) (Android) [5]
- [Subtracks](https://play.google.com/store/apps/details?id=com.subtracks) (Android) [6]
- [SonicLair](https://play.google.com/store/apps/details?id=tech.logica10.soniclair) (Android) [7]
- [Symfonium](https://symfonium.app/) (Android) [8]
- [Tempo](https://github.com/CappielloAntonio/tempo) (Android) [9]
- [Tempus](https://github.com/eddyizm/tempus) (Android, fork of Tempo) [9]
- [Clementine](https://www.clementine-player.org/) (Windows/Linux/MacOS, tested on Windows)
- [Feishin](https://github.com/jeffvli/feishin/releases) (Windows/Linux/MacOS, tested on Windows)
- [sonixd](https://github.com/jeffvli/sonixd/releases) (Windows/Linux/MacOS, tested on Windows, superseded by Feishin)
- [Strawberry Music Player](https://www.strawberrymusicplayer.org/#) (Windows/Linux/MacOS, tested on Windows)
- [Supersonic](https://github.com/dweymouth/supersonic) (Windows/Linux/MacOS, tested on Windows) [10]
- [Tauon Music Box](https://github.com/Taiko2k/TauonMusicBox) (Windows/Linux, tested on Windows)
- [Soundwaves](https://www.tellini.org/products/ios/soundwaves/) (iOS)
- [play:Sub](http://michaelsapps.dk/playsubapp/) (iOS) [11]
- [Nautiline](https://apps.apple.com/us/app/nautiline-opensubsonic-client/id6755918140) (iOS)
- [RoadSonic](https://www.roadsonic.com/) (iOS)
- [SubMusic](https://apps.garmin.com/en-US/apps/600bd75f-6ccf-4ca5-bc7a-0a4fcfdcf794) (Garmin watch) [12]
- [Jamstash](https://github.com/tsquillario/Jamstash) (web browser) [13]
- [Airsonic (refix)](https://github.com/tamland/airsonic-refix) (web browser)
- [Airdrome](https://github.com/JPGuillemin/Airdrome) (web browser)
- [tinysub](https://devins.page/tinysub) (web browser)

[1] Starting from the DSub version 5.5.1, there is a server option "Authorization Basic headers" which must be *unselected*. Also versions 5.3.2 and older can be used as they never send those headers. Versions in the range [5.3.3, 5.5.0] cannot be used, unless you apply a [bit clumsy workaround](https://github.com/owncloud/music/wiki/Subsonic,-Workaround-for-using-DSub-5.4.4).

[2] Works starting from the version 0.5.0. The token/salt authentication should be disabled from the server settings of Audinaut.

[3] Not compatible with Music app versions older than 0.14.1. The option "Force plain password authentication" must be ticked in the server settings (in older versions, the corresponding setting was called "Enable support for LDAP users").

[4] Substreamer version 5.0.27 has been tested to work while some older versions were not compatible. The option "Use Legacy Authentication" must be enabled when setting up the server connection.

[5] Requires Music v1.3.1 or newer

[6] Select "Force plaintext password"

[7] Select "Use plaintext password"

[8] Select "Legacy authentication"

[9] Select "Low security"

[10] Select "Use legacy authentication"

[11] The option to disable the token authentication must be selected

[12] The app can use both Subsonic and Ampache APIs. Using Ampache API is recommended, but it requires Music app v0.15.1 or higher.

[13] With Music app versions prior to 1.0.2, you need to change the `Protocol` to `json` in the Jamstash settings for the music playback and album art loading to work. On Music app versions older than 1.7.0 you may experience infinite redirection problem if Jamstash is not served from the same server which is running the Nextcloud instance.