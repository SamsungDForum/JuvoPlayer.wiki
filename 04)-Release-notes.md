## Features and release notes

  * [JuvoPlayer 1.4.7 (beta)](#JuvoPlayer-1.4.7-(beta))
  * [JuvoPlayer 1.4.6 (beta)](#JuvoPlayer-1.4.6-(beta))
  * [JuvoPlayer 1.4.5 (beta)](#JuvoPlayer-1.4.5-(beta))
  * [JuvoPlayer 1.4.4 (beta)](#JuvoPlayer-1.4.4-(beta))
  * [JuvoPlayer 1.4.3 (beta)](#JuvoPlayer-1.4.3-(beta))

#**JuvoPlayer 1.4.7 (beta)**
1. Features:
* All features of the JuvoPlayer 1.4.6
* Static splash screens for Open GL and Xamarin GUIs
* JuvoPlayer backend stability improvements

2. Known issues:
* Multitasking - switching between runing apps - video sometimes do not recover

**JuvoPlayer 1.4.6 (beta)**
1. Features:
* All features of the JuvoPlayer 1.4.5
* Update - sync with the original GitHub project - of the RTSP module code (see dependencies)
* Memory management optimizations (stability improvements)
* Support for x86 processors architecture (TV emulator)
* SimplePlayer GUI project added for illustrating simple playback scenario
2. Known issues:
* Multitasking - switching between runing apps - video sometimes do not recover

**JuvoPlayer 1.4.5 (beta)**
1. Features:
* All features of the JuvoPlayer 1.4.4
* The FFW and REW 'in progress' on screen notification
* Live Stream sample change to 'Big Buck Bunny' video clip
2. Known issues:
* RTP/RTSP playback does not start (regresion)
* Not enoght memory for UHD Widevine DRMed video (Tears of steel)
* Multitasking - switching between runing apps - video sometimes do not recover

**JuvoPlayer 1.4.4 (beta)** 
1. Features:
* All features of the JuvoPlayer 1.4.3
* The Smart Hub Preview related modifications (deep links backend change)
* Multitasking requirement implementation (https://developer.samsung.com/tv/develop/guides/fundamentals/multitasking)
* Widevine DRMed content playback (unstable)
2. Known issues:
* RTP/RTSP playback does not start (regresion)
* Not enoght memory for UHD Widevine DRMed video (Tears of steel)
* Multitasking - switching between runing apps - video sometimes do not recover

**JuvoPlayer 1.4.3 (beta)** includes:
1. Xamarin Forms and Tizen OpenGL Native based user interface capable to:
* Select video clip from a list
* Start of selected video playback
* Pause of video playback
* Stop of video playback
* Fast Forward & Rewind (MPEG-DASH only) 
2. MPEG DASH streaming protocol - fragmented and chunked mp4 (byte range) containers support.
3. MPEG DASH + PlayReady DRM decryption and playbackof FHD and UHD content.
4. MP4 over HTTP protocol (download and demuxing by FFMPEG lib)
5. HLS (downloading and demuxing by FFMPEG)
6. RTP/RTSP (download by third party RTP library demuxing with FFMPEG)
7. SRT subtitles rendered in the clean HD, FHD, UHD VOD content streamed over MPEG-DASH protocol.
8. Web VTT subtitles rendered in the clean HD, FHD, UHD VOD content streamed over MPEG-DASH protocol.
9. Picture quality manual selection on VOD content streamed over the MPEG-DASH protocol.
10. Live MPEG DASH streams playback
11. Adaptive playback quality depending on the available bandwidth
12. The [Smart Hub Preview][smarthubprevlink] including deeplink launch