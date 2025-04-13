The following is valid for the **Music v2.1.0** and later.

There are a few configuration possibilities available for the cloud admins which influence the behavior of the external audio streams (aka Internet radio channels). However, using the default settings should usually be the most trouble-free option and give the best compatibility with little hassle. 

If using the default settings and some stream does not play, then the first thing to check is if that stream works on any other player. For many streams, it's possible to play them directly in the web browser by pasting the stream URL to the address bar. For the other working streams, it's usually possible to play them using the [VLC](https://www.videolan.org/) media player. When a stream fails to play, it's also worth checking the browser development console for any hints. On most desktop browsers, this can be opened with the F12 key.

If you find a stream which doesn't work on the Music app but works using VLC or the browser directly, then feel free to [report an issue](https://github.com/owncloud/music/issues).

If none of the radio streams work on your installation, then a possible cause may be the option `allow_url_fopen` in the configuration file `php.ini`. Make sure there's the line `allow_url_fopen = On` somewhere within the file. Not having this option may cause problems also with some other features of the Music app.

### Considerations with non-default [settings](https://github.com/owncloud/music/wiki/Admin-settings)

1. In case [music.relay_radio_stream](https://github.com/owncloud/music/wiki/Admin-settings#musicrelay_radio_stream) is disabled, the playback of "normal" audio streams (i.e. not [HLS](https://en.wikipedia.org/wiki/HTTP_Live_Streaming)-type) works so that the web browser streams the audio directly from the origin source URL. There are two typical reasons which may cause this to fail:
    1. The origin URL has not been whitelisted using the configuration key [music.allowed_stream_src](https://github.com/owncloud/music/wiki/Admin-settings#musicallowed_stream_src). If this is the case, the browser Content-Security-Policy will block the streaming.
    2. You have a secure HTTPS connection to your cloud but the stream source URL uses plain HTTP. All modern web browsers block such "mixed access" by default. You may be able to enable "less secure content" from the page-specific settings of your browser.

2. [HLS](https://en.wikipedia.org/wiki/HTTP_Live_Streaming)-type streams are always relayed via the cloud server, regardless of the settings mentioned above. If the cloud admin doesn't want that, then the behavior can be disabled with the key [music.enable_radio_hls](https://github.com/owncloud/music/wiki/Admin-settings#musicenable_radio_hls) but then those streams cannot be played on the browser at all. Because of the relaying, these streams don't require any whitelisting.