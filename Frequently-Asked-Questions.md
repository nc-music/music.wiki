### Why can Chrome/Chromium just playback MP3 files?

The HTML5 Audio implementation has [some issue](https://code.google.com/p/chromium/issues/detail?id=111281) which causes random stalling of playback. Therefore I decide to switch to the Flash fallback which just support MP3 as audio file format.