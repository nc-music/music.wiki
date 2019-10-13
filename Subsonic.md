Starting form version 0.11.0, the Music app supports also the Subsonic interface (API v1.4.0). There are many Subsonic compatible client applications but not all of them work with the Music app or at all. This is a list of Subsonic clients which have been tested to be compatible:

- [Subsonic Music Streamer](https://play.google.com/store/apps/details?id=net.sourceforge.subsonic.androidapp&hl=en) (Android)
- [DSub](https://f-droid.org/packages/github.daneren2005.dsub/) (Android) (*)
- [Supersonic](https://www.microsoft.com/fi-fi/p/supersonic/9wzdncrdmspv?rtc=1&activetab=pivot:overviewtab) (Windows)
- [Clementine](https://www.clementine-player.org/) (Multi-platform, tested on Windows)

(*) When using DSub, you should untick the option "Browse By Tags" when defining the server settings for the client. Otherwise DSub will use API version newer than the one supported by the Music app. Note that we still enable browsing by metadata tags, i.e. Music app misuses the old API a bit.