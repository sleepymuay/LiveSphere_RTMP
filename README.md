# LiveSphere Stream Server

A Windows app that receives a live stream from vMix (RTMP or SRT) and shares it on the local network, with a dashboard.

- Watch in any web browser, or pull the stream by HLS, RTMP or SRT
- Live preview, bitrate graph, viewer list and recording
- Built-in updates

## Install

1. Download `LiveSphere-Stream-Server-Setup.exe` from the [latest release](https://github.com/sleepymuay/LiveSphere_RTMP/releases/latest).
2. Run it. The installer is not code-signed, so Windows may show a warning: choose **More info**, then **Run anyway**.
3. In vMix, choose **Custom RTMP Server** with the URL `rtmp://127.0.0.1:1935/live` and the stream key `vmix`.

Needs 64-bit Windows. Includes [MediaMTX](https://github.com/bluenviron/mediamtx) and [Node.js](https://nodejs.org).
