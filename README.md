# Parallel

A Chrome extension that lets a room of people browse the same page together. One person navigates, everyone else's cursor, clicks, scrolling and text inputs follow.

## What it does

- Join a room by room ID and a display name from the extension popup.
- The first person in a room is the host. If the host leaves, the next member takes over.
- The host can kick members from the popup.
- Captures your cursor position, clicks, scroll position, page navigation and input changes, and replays other members' events on your page.
- Late joiners get the room's current URL from the server so they can land on the same page.

## How it works

```
content scripts (capture)  ->  background service worker  ->  Socket.IO server  ->  other members
                                                                                      |
content scripts (replay)   <-  background service worker  <---------------------------+
```

- **Capture.** `apps/extension/src/content/` has one tracker per event type (cursor, click, scroll, input, navigation). Each sends events to the background worker with `chrome.runtime.sendMessage`.
- **One socket.** The background service worker owns the only Socket.IO connection. Content scripts used to open their own, which duplicated connections, so `socketClient.ts` is left unused.
- **Replay.** `apps/extension/src/replay/` routes incoming events by type and applies them to the page (cursor, click, input, navigation, scroll).
- **Server.** A small Express and Socket.IO server relays events to everyone else in the room. It keeps rooms, members, the host and the current URL in memory. Restarting it clears all rooms.

`apps/web`, `packages/shared-types` and `packages/shared-utils` are empty placeholders. The event types currently live in `apps/extension/src/types/events.ts`, with a note that they should move into `shared-types`.

## Stack

- Extension: TypeScript, Vite, Chrome Manifest V3, `socket.io-client`
- Server: Node, Express 5, Socket.IO, `ts-node-dev`
- pnpm workspace (`apps/*`, `packages/*`)

## Run it locally

```bash
pnpm install

# server, listens on port 3001
pnpm --filter server dev

# extension, builds to apps/extension/dist
pnpm --filter extension build
```

Then open `chrome://extensions`, turn on Developer mode, choose "Load unpacked" and select `apps/extension/dist`. Open the popup in two browser profiles, join the same room ID, and move your mouse.

The server URL is hardcoded to `http://localhost:3001` in `apps/extension/src/background/background.ts`. No env vars. No tests.

## Notes

A team project, early stage: capture, replay and rooms work in code; there is no web app yet, no auth, and the server has no persistence.

Built by [justhashim](https://github.com/justhashim), [Away87](https://github.com/Away87), [Jiya54](https://github.com/Jiya54) and [khanzaaa07](https://github.com/khanzaaa07).
