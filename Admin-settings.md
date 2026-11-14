The following keys may be defined in the file `<cloud root>/config/config.php` for server-wide settings of the Music app. This description is valid for **Music v3.3.0** and later. On older versions, some of the keys are not present and some have different default values.

### music.lastfm_api_key

To see the artist biography and other information from Last.fm in the details view, you need to create an API account with Last.fm. For this, use the [Last.fm form](https://www.last.fm/api/account/create). Only 'Contact email' and 'Application name' need to be filled in the form. You are then provided with an API key which should be used as a value for this key. For more details, see the [tutorial](Setting-up-Last.fm-connection). To allow scrobbling to Last.fm, also [`music.lastfm_api_secret`](#musiclastfm_api_secret) is needed.

### music.lastfm_api_secret

To enable scrobbling to Last.fm, the API secret needs to be configured in addition to [`music.lastfm_api_key`](#musiclastfm_api_key). When both API key and secret are present, the users are allowed to connect their Nextcloud account to their Last.fm account, enabling the scrobbling of their music listening to Last.fm. *New in Music v2.5.0.*

### music.cover_size

Large album cover images are down-scaled to this size on the server before providing them for the web browser or the Subsonic/Ampache client. Smaller images are not up-scaled. The default size is `380` pixels. The value should be given as a single integer.

### music.relay_podcast_stream

When enabled, the podcast audio streams are relayed to the web browser via the cloud server. When disabled, the web browser plays the streams directly from their original source. In the latter case, the source needs to be allowed by the setting [`music.allowed_stream_src`](#musicallowed_stream_src). The default is `true`.

### music.relay_radio_stream

When enabled, the internet radio audio streams are relayed to the web browser via the cloud server. When disabled, the web browser plays the streams directly from their original source. In the latter case, the source needs to be allowed by the setting [`music.allowed_stream_src`](#musicallowed_stream_src). The default is `true`.

### music.relay_radio_stream_on_share

Like [`music.relay_radio_stream`](#musicrelay_radio_stream) but affects only playlist files in link-shared folders. The default is to use the value of [`music.relay_radio_stream`](#musicrelay_radio_stream).

### music.relay_radio_stream_on_api

Like [`music.relay_radio_stream`](#musicrelay_radio_stream) but affects the Ampache API clients. The default is to use the value of [`music.relay_radio_stream`](#musicrelay_radio_stream). *New in Music v3.2.0.*

### music.relay_podcast_stream_on_api

Like [`music.relay_podcast_stream`](#musicrelay_podcast_stream) but affects the Ampache API clients. The default is to use the value of [`music.relay_podcast_stream`](#musicrelay_podcast_stream). *New in Music v3.2.0.*

### music.enable_radio_hls

Enable streaming HLS-type radio stations. These are always relayed via the cloud server. Default is `true`. When enabled, the sources `data:` and `blob:` will be added to the Content-Security-Policy header [media-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/media-src).

### music.enable_radio_hls_on_share

Like [`music.enable_radio_hls`](#musicenable_radio_hls) but affects only playlist files in link-shared folders. The default is to use the value of  [`music.enable_radio_hls`](#musicenable_radio_hls).

### music.allowed_stream_src

Array of allowed radio and podcast streaming hosts. These are not needed for HLS-type streams. Non-HLS stream sources need to be allowed if and only if the streams are *not* relayed via the cloud server. Default is `[]`, i.e. no sources are allowed. If you are not concerned about the security implications, it's possible to allow any source URL by defining the value `['http://*:*', 'https://*:*']`. The given URLs will be added to the Content-Security-Policy header [media-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/media-src).

### music.allow_local_remote_servers
Allow loading podcast feeds and audio streams from internal/private IP addresses. To prevent abuse by malicious actors, streams from such sources are never relayed through the Nextcloud server, even when [`music.relay_radio_stream`](#musicrelay_radio_stream) and [`music.relay_podcast_stream`](#musicrelay_podcast_stream) are enabled. Hence, streaming from an internal IP usually requires also configuring the [`music.allowed_stream_src`](#musicallowed_stream_src). The default value is the value of the setting `allow_local_remote_servers` (a Nextcloud-wide setting for similar purposes which defaults to `false`). *New in Music v3.3.0.*

### music.podcast_auto_update_interval

The interval for automatic podcast update checks in hours. Decimal value can be used for sub-hour resolution. Negative value will disable automatic updating. The default value is `24` hours.
Note: the update rate is limited also by the execution rate of your cloud background task.

### music.ampache_api_default_ver

The Ampache API major version to use in case the client doesn't specify any version. The default is `6`.

### music.ampache_session_expiry_time

The Ampache session expiry time in seconds. The default is `6000` and the maximum is `31536000`.

### music.default_volume

The default volume to use when the previous user setting cannot be restored. Range `1`..`100`, default `50`. *New in Music v3.2.0.*

### music.tag_enabled_id3v1

Enable scanning of the ID3v1.x tags. Default `false`. *New in Music v3.2.0.*

### music.tag_enabled_id3v2

Enable scanning of the ID3v2.x tags. Default `true`. *New in Music v3.2.0.*

### music.tag_enabled_lyrics3

Enable scanning of the Lyrics3 tags. Default `false`. *New in Music v3.2.0.*

### music.tag_enabled_ape

Enable scanning of the APE tags. Default `true`. *New in Music v3.2.0.*

### music.use_ffmpeg

Use `ffmpeg` to transcode the audio streams in the Subsonic and Ampache APIs, when the client requests transcoding. *New in Music v3.3.0.*
Possible values:
- `true` (default): Use `ffmpeg` binary found from the path if present
- `false`: Never user `ffmpeg` to transcode audio streams
- <path_to_ffmpeg>: Use `ffmpeg` binary path from this path, e.g. `'/bin/custom_ffmpeg'`
