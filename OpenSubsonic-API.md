The original [Subsonic API](https://www.subsonic.org/pages/api.jsp) reached its final version 1.16.1 many years ago and hasn't been maintained since. After that, numerous Subsonic-compatible clients and servers have been created as open source projects, while the original Subsonic server is closed source.

[OpenSubsonic API](https://opensubsonic.netlify.app/docs/) is an open source initiative to create backward-compatible extensions for the original Subsonic API. It's supported by several servers and clients and being actively developed. The Subsonic server back-end in the Nextcloud Music app supports some of these extensions.

### Extensions supported in Nextcloud Music v3.2.0

- All [subsonic-response](https://opensubsonic.netlify.app/docs/responses/subsonic-response/) objects have the added fields `openSubsonic`, `type`, and `serverVersion`
  * `type` is "nextcloud music"
- New authentication mechanism [apiKeyAuthentication](https://opensubsonic.netlify.app/docs/extensions/apikeyauth/):
  * The client may pass the argument `apiKey` instead of `u` and `p`
  * Endpoint [`tokenInfo`](https://opensubsonic.netlify.app/docs/endpoints/tokeninfo/) may be used to get the user name matching the apiKey
- [HTTP POST data](https://opensubsonic.netlify.app/docs/api-reference/#post-support) supported for passing the API method arguments
- Endpoint [`search3`](https://opensubsonic.netlify.app/docs/endpoints/search3/) allows getting the whole library with the empty argument `query=`
- Endpoint [`getOpenSubsonicExtensions`](https://opensubsonic.netlify.app/docs/endpoints/getopensubsonicextensions/)
- Endpoint [`getLyricsBySongId`](https://opensubsonic.netlify.app/docs/endpoints/getlyricsbysongid/)
  * The `lang` field is always returned as "xxx"
  * The `offset` field is always returned as 0 because the timestamps returned are already adjusted with the offset by the Music app
- Endpoint [`getPodcastEpisode`](https://opensubsonic.netlify.app/docs/endpoints/getpodcastepisode/)
- Endpoints [`getPlayQueueByIndex`](https://opensubsonic.netlify.app/docs/endpoints/getplayqueuebyindex/) and [`savePlayQueueByIndex`](https://opensubsonic.netlify.app/docs/endpoints/saveplayqueuebyindex/)
- The response type [`Child`](https://opensubsonic.netlify.app/docs/responses/child/) has the added fields `played`, `sortName`, `mediaType`, `bpm`, `displayComposer`, `contributors[role='composer']`, `comment`, `musicBrainzId`, `replayGain`, `samplingRate`
- The response types [`AlbumID3`](https://opensubsonic.netlify.app/docs/responses/albumid3/) and [`AlbumID3WithSongs`](https://opensubsonic.netlify.app/docs/responses/albumid3withsongs/) have the added fields `sortName`, `genres`, `musicBrainzId`, `isCompiation`, `recordLabels`
- The response type [`ArtistID3`](https://opensubsonic.netlify.app/docs/responses/artistid3/) has the added fields `sortName`, `roles`, `musicBrainzId`