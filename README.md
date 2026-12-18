# Jitsi Meeting Creation Site

A minimal static site for starting a video call with a single click, using the Jitsi Meet IFrame API.

Live site: https://jitsi-vert.vercel.app/

## Features

- **Start A Meeting Immediately** - opens `meet.html`, which embeds a Jitsi meeting (room `farooqasharJitsi`, 1100x700) via the IFrame API served from `8x8.vc`.
- **Customize Meeting Link** - opens https://meet.jit.si/ in a new tab to pick a custom room name.

## Tech stack

- Plain HTML and CSS (no build step)
- Bootstrap 4.5.2 and jQuery 3.5.1 (from CDNs)
- Jitsi Meet External API (`https://8x8.vc/external_api.js`)
- Hosted on Vercel

## Run locally

There is no build or install step. Open `index.html` in a browser, or serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project structure

```
index.html   Landing page with the two meeting buttons
meet.html    Embedded Jitsi meeting (JitsiMeetExternalAPI)
styles.css   Page styles
```
