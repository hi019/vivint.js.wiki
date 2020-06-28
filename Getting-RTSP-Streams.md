Vivint provides multiple RTSP feeds for each camera:

* Local: eg `rtsp://PANEL_LOCAL_IP:8554/Video-59_SD` - only reachable via LAN
* Global: eg `rtsp://livevid.vivint.com:443/XXXXXXXX/XXXX/Video-XX_SD` - reachable from anywhere, does not require authentication

Here's how to obtain them:

## Project setup
1. Clone vivint.js
2. Install dependencies: `npm install` or `yarn`
3. Open `examples/rtsp-stream.ts` and change `username` and `password` 

## Local RTSP
1. Run the RTSP fetcher example: `npx ts-node examples/rtsp-stream.ts` (or without `npx`: `node_modules/.bin/ts-node examples/rtsp-stream.ts`
2. All your cameras should be listed under `DEVICES`. On each camera there is a `cous` property, which is the local RTSP stream URL, and `n` which is the camera name.
3. If your output is like mine, the IP listed for `cous` does not exist on my network (it is supposed to be the local IP of your panel). However the rest of the URL is correct, so just replace the IP with your panel's local IP (can find by doing network scan). Save that URL.
4. Now we need authentication. In the script output, you will see `username` and `password` simply add those to the RTSP URL from the last step like this: `rtsp://username:password@XX.XXX.XX.XX:8554/Video-XX_SD`
5. Now you have your local RTSP stream! Note that the default is `_SD` is indicated by the path. If you remove `_SD` it should be HD (eg `rtsp://username:password@XX.XXX.XX.XX:8554/Video-XX_SD` -> `rtsp://username:password@XX.XXX.XX.XX:8554/Video-XX`)

## Global RTSP
1. Run the RTSP fetcher example: `npx ts-node examples/rtsp-stream.ts` (or without `npx`: `node_modules/.bin/ts-node examples/rtsp-stream.ts`
2. All your cameras should be listed under `DEVICES`. Each camera has a `n` property, which is the camera name, and `ceu`, which is your global RTSP stream. No authentication is required, but remember if Vivint goes down then this feed will not work. Also, the local RTSP feed is probably faster because it fetches the feed directly from the device, where the global RTSP feed does `VLC > Vivint > Your Panel`