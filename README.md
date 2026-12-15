# PlayerKit

[Documentation](https://imnurav.github.io/playerkit/) · [Release notes](./apps/docs/content/changelog) · [Development](#development)

PlayerKit plays HLS streams, YouTube videos, and progressive video files. Use the React player with built-in controls, build your own interface with hooks, or use the playback engines directly without React.

## What's new in [v0.0.7](./apps/docs/content/changelog/v0.0.7.mdx)

- **Source detection** now takes priority over the `type` prop. Use `type` for sources without a recognizable format.
- **Logging** is off by default. Set `logLevel="info"` on `<Player>` to see which engine it selects. The logger is shared across player instances.

## 📦 Packages

| Package                                | Version                                                                                                                                      | Description                                  |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| [`@playerkit/core`](./packages/core)   | [![npm version](https://img.shields.io/npm/v/@playerkit/core?color=blue&style=flat-square)](https://www.npmjs.com/package/@playerkit/core)   | Headless playback engine (HLS, YouTube, MP4) |
| [`@playerkit/react`](./packages/react) | [![npm version](https://img.shields.io/npm/v/@playerkit/react?color=blue&style=flat-square)](https://www.npmjs.com/package/@playerkit/react) | Complete React video player                  |
| [`@playerkit/ui`](./packages/ui)       | [![npm version](https://img.shields.io/npm/v/@playerkit/ui?color=blue&style=flat-square)](https://www.npmjs.com/package/@playerkit/ui)       | Extensible UI components & CSS framework     |

---

## Installation

For a React app with React and React DOM 18 or newer, choose one command. The React package includes Core and UI as dependencies.

```bash
# npm
npm install @playerkit/react

# yarn
yarn add @playerkit/react

# pnpm
pnpm add @playerkit/react

# bun
bun add @playerkit/react
```

If you import directly from `@playerkit/core` or `@playerkit/ui`, add that package as a direct dependency too.

---

## ⚡ Quick Start

### Drop in the player

The main `<Player>` component automatically detects the media type (HLS, YouTube, or progressive MP4) based on the `src` URL or video ID. Styling is **automatically loaded** inside the player component itself—you do not need to manually import CSS at your app entry point.

```tsx
import { Player } from "@playerkit/react";

function App() {
  return (
    <Player
      src="https://example.com/stream.m3u8" // Or a YouTube URL / Video ID
      style={{ width: "100%", maxWidth: 900 }}
    />
  );
}
```

### How the player selects an engine

`<Player>` checks the source in this order.

1. A path ending in `.m3u8` selects HLS, even with a query string or fragment.
2. A YouTube URL or an 11-character YouTube video ID selects YouTube.
3. A progressive file (`.mp4`, `.m4v`, `.webm`, `.ogv`, or `.ogg`), `blob:` URL, or `data:` URI selects the MP4 engine.
4. For other sources, the player uses `type` if supplied and defaults to HLS.

For example, an endpoint that returns an MP4 file may have no file extension.

```tsx
import { Player } from "@playerkit/react";

<Player src="https://example.com/media/42" type="mp4" />;
```

### Specialized players

Use a format-specific component to bypass detection.

#### `<HlsPlayer>`

Use `HlsPlayer` when you know the source is always an HLS stream. It accepts a `poster` prop to show a thumbnail before playback begins.

```tsx
import { HlsPlayer } from "@playerkit/react";

<HlsPlayer
  src="https://example.com/stream.m3u8"
  poster="https://example.com/thumbnail.jpg"
  autoPlay
  muted
/>;
```

#### `<YoutubePlayer>`

`YoutubePlayer` is a first-class exported component for YouTube content. It accepts a full YouTube URL **or** a bare video ID.

```tsx
import { YoutubePlayer, preloadYouTubeApi } from "@playerkit/react";

// Optional, in a browser event handler before opening the video
preloadYouTubeApi();
<YoutubePlayer src="dQw4w9WgXcQ" />;
```

Call `preloadYouTubeApi()` in the browser before mounting the player to start loading the YouTube IFrame API early. Both `@playerkit/react` and `@playerkit/core` export this optional helper.

#### `<Mp4Player>`

```tsx
import { Mp4Player } from "@playerkit/react";

<Mp4Player src="https://example.com/video.mp4" />;
```

---

## Styling & Modular CSS

`@playerkit/ui` ships **four separate CSS files** so each player bundle only pulls in what it needs:

| File                               | Contents                                    | Auto-imported by                                            |
| ---------------------------------- | ------------------------------------------- | ----------------------------------------------------------- |
| `@playerkit/ui/styles/common.css`  | Shared controls, progress bar, overlays     | `<HlsPlayer>`, `<YoutubePlayer>`, `<Mp4Player>`, `<Player>` |
| `@playerkit/ui/styles/hls.css`     | Native HLS `<video>` element overrides      | `<HlsPlayer>`, `<Player>` (when HLS)                        |
| `@playerkit/ui/styles/youtube.css` | YouTube iframe scaling & poster handling    | `<YoutubePlayer>`, `<Player>` (when YouTube)                |
| `@playerkit/ui/styles/mp4.css`     | Progressive MP4 `<video>` element overrides | `<Mp4Player>`, `<Player>` (when MP4)                        |

The React components import the shared styles and their format-specific styles automatically.

If your project requires manual CSS importing (such as when building a completely headless custom player using our hooks), you can import the stylesheet segments individually:

```tsx
// Core variables, control bar, Settings panel, Error/Buffering overlays
import "@playerkit/ui/styles/common.css";

// Styles specific to the native HTML5 video element (HLS Player)
import "@playerkit/ui/styles/hls.css";

// Styles specific to the YouTube iframe API layer
import "@playerkit/ui/styles/youtube.css";

// Styles specific to the progressive video element (MP4 Player)
import "@playerkit/ui/styles/mp4.css";
```

Alternatively, you can import the full, backwards-compatible monolithic bundle:

```tsx
import "@playerkit/ui/styles";
```

---

## Props Reference

HLS and YouTube support the `live` options. HLS and MP4 support `tokenFetcher` and `tokenRefresher`.

### Player Props

| Prop                | Type                               | Default                              | Description                                                                                                   |
| ------------------- | ---------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `src`               | `string`                           | —                                    | Source URL (HLS stream `.m3u8`, YouTube URL/ID, or progressive MP4)                                           |
| `type`              | `"hls" \| "youtube" \| "mp4"`      | —                                    | Fallback when the source format is unknown                                                                    |
| `logLevel`          | `LogLevel`                         | `"none"`                             | Shared logging level. Accepts `debug`, `info`, `warn`, `error`, or `none`.                                    |
| `autoPlay`          | `boolean`                          | `false`                              | Start playing as soon as possible                                                                             |
| `muted`             | `boolean`                          | `false`                              | Begin muted (required for autoplay in most browsers)                                                          |
| `controls`          | `boolean`                          | `true`                               | Show the built-in control bar                                                                                 |
| `poster`            | `string`                           | —                                    | Thumbnail URL shown before playback begins (HLS/MP4 only)                                                     |
| `theme`             | `string`                           | `"default"`                          | Theme name                                                                                                    |
| `seekStep`          | `number`                           | `10`                                 | Keyboard / tap seek amount in seconds                                                                         |
| `playbackRates`     | `number[]`                         | `[0.25, 0.5, 0.75, 1, 1.25, 1.5, 2]` | Available speed options shown in settings                                                                     |
| `keyboard`          | `boolean`                          | `true`                               | Enable keyboard shortcuts                                                                                     |
| `tokenFetcher`      | `TokenFetcher`                     | —                                    | Async function to resolve secure stream URLs initially                                                        |
| `tokenRefresher`    | `TokenRefresher`                   | —                                    | Async function to resolve secure stream URLs for background refreshes                                         |
| `live`              | `LiveConfig`                       | `{}`                                 | Live stream engine settings (see below)                                                                       |
| `customization`     | `PlayerCustomization`              | `{}`                                 | Hide/show UI elements                                                                                         |
| `themeOverrides`    | `Record<string, string>`           | `{}`                                 | CSS variable overrides (branding)                                                                             |
| `style`             | `CSSProperties`                    | —                                    | Inline styles on the root element                                                                             |
| `className`         | `string`                           | —                                    | CSS class on the root element                                                                                 |
| `onPlayerReady`     | `(player: PlayerControls) => void` | —                                    | Called when player instance is ready                                                                          |
| `disableDevOptions` | `boolean`                          | `false`                              | Enable active protection to block DevTools, context menus, drag-and-drop, and hotkeys. Auto-resumes on close. |

---

### `live` options

```ts
type LiveConfig = {
  syncDuration?: number; // Seconds behind live edge before "Go Live" shows (default: 5)
  lowLatency?: boolean; // Enable hls.js Low-Latency HLS mode (default: false)
  dvr?: boolean; // Force-enable/disable seekable DVR mode (optional; YouTube Live auto-probes if omitted)
};
```

---

### `customization` options

```ts
type PlayerCustomization = {
  showPlayButton?: boolean; // Play/pause button (default: true)
  showTimeDisplay?: boolean; // Time & duration text (default: true)
  showSettings?: boolean; // Quality/speed gear menu (default: true)
  showFullscreen?: boolean; // Fullscreen button (default: true)
  showCenterOverlay?: boolean; // Center tap-to-seek overlay (default: true)
  showObjectFitButton?: boolean; // Stretch/fit toggle (default: true)
  volumeControl?: "vertical" | "horizontal" | "hidden"; // default: "vertical"
  centerOverlayGap?: number; // Gap around center overlay in px (default: 80)
  centerIconScale?: number; // Scale multiplier for the center play/pause icon (default: 1)
  objectFit?: "contain" | "cover" | "fill"; // default: "contain"
  mobile?: {
    showCenterOverlay?: boolean; // Show center gestures overlay on mobile (default: false)
  };
};
```

---

## Live Stream Features

The player has a fully rethought live engine:

### LIVE / Go Live badge

- **LIVE** (green) — you are within `live.syncDuration` seconds of the live edge
- **⚡ Go Live** — you have drifted behind; tap to jump back instantly

### Auto speed-reset

If you set playback speed to **2×** to catch up to a live stream, the player **automatically resets it back to 1×** the moment you reach the live edge — preventing the stream from running ahead and causing constant buffering.

### DVR scrubbing

If the stream has a DVR window, you can scrub back in time. The player shows the full seekable window and lets you seek back with the progress bar.

- **HLS Streams**: DVR bounds are parsed directly from the manifest index.
- **YouTube Live**: Probed programmatically via a background active probe ~1.4 seconds after playback starts.
  - **Seekable (DVR enabled)**: Full scrubbing, sliding, seek buttons, and the "Go Live" badge are active.
  - **Non-Seekable (Run-only-live)**: The progress bar is disabled, the seek thumb is hidden, and controls are simplified to prevent invalid seek jumps.
  - **Zero Layout Shifts**: Controls are synchronized and hidden for the first 1.4 seconds of playback while the probe runs, ensuring they fade in directly in their correct state.

---

## Token Authentication

For secure, signed streams:

```tsx
import { HlsPlayer } from "@playerkit/react";
import type { TokenFetcher } from "@playerkit/react";

const tokenFetcher: TokenFetcher = async ({ src, signal }) => {
  // Call your backend to exchange a video ID for a signed URL
  const res = await fetch("/api/video-token", {
    method: "POST",
    signal,
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ url: src }),
  });
  const data = await res.json();
  if (!data.video_url) throw new Error(data.message ?? "Token fetch failed");
  return {
    url: data.video_url,
    expiresIn: data.expires_in, // optional: player auto-refreshes before expiry
  };
};

function CourseVideo({ videoId }: { videoId: string }) {
  return (
    <HlsPlayer
      src={`https://api.example.com/video/${videoId}`}
      tokenFetcher={tokenFetcher}
      autoPlay
      muted
    />
  );
}
```

---

## Browser interaction restrictions

Set `disableDevOptions` to block the context menu, dragging, and selected keyboard shortcuts inside the player. Playback may pause when developer tools are detected. These browser controls cannot prevent network capture or enforce access to a stream.

```tsx
<HlsPlayer src="https://example.com/stream.m3u8" disableDevOptions />
```

---

## Branding / Theme Overrides

Override CSS variables to match your brand:

```tsx
<HlsPlayer
  src="..."
  theme="default"
  themeOverrides={{
    "--pk-accent": "#e91e63", // Main accent color (progress bar, buttons)
    "--pk-bg": "rgba(0,0,0,0.85)", // Control bar background
    "--pk-text": "#ffffff", // Text color
    "--pk-radius": "12px", // Border radius
  }}
/>
```

---

## Using Hooks Directly (Headless React)

For a custom UI, you can skip the default player component wrappers and use our headless React hooks directly.

### 1. `useHlsPlayer` (for HLS streams)

```tsx
import { useHlsPlayer } from "@playerkit/react";

function CustomHlsPlayer() {
  const { rootRef, videoRef, player, state } = useHlsPlayer({
    src: "https://example.com/stream.m3u8",
    autoPlay: true,
  });

  return (
    <div ref={rootRef} style={{ position: "relative" }}>
      <video ref={videoRef} style={{ width: "100%" }} />
      <div>
        <button onClick={() => player?.togglePlay()}>
          {state?.isPlaying ? "Pause" : "Play"}
        </button>
        {state?.isLive && !state.isAtLiveEdge && (
          <button onClick={() => player?.seekToLive()}>⚡ Go Live</button>
        )}
        <span>Speed: {state?.playbackRate}×</span>
        {state?.error && <p>Error: {state.error.message}</p>}
      </div>
    </div>
  );
}
```

### 2. `useYoutubePlayer` (for YouTube streams)

```tsx
import { useYoutubePlayer } from "@playerkit/react";
import { useRef } from "react";

function CustomYoutubePlayer() {
  const containerRef = useRef<HTMLDivElement>(null);
  const rootRef = useRef<HTMLDivElement>(null);

  const { player, state } = useYoutubePlayer({
    src: "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    containerRef,
    fullscreenRef: rootRef,
    autoPlay: true,
  });

  return (
    <div
      ref={rootRef}
      style={{ position: "relative", width: 640, height: 360 }}
    >
      {/* The YouTube iframe will be dynamically injected here */}
      <div ref={containerRef} style={{ width: "100%", height: "100%" }} />
      <div style={{ position: "absolute", bottom: 10, left: 10 }}>
        <button onClick={() => player?.togglePlay()}>
          {state?.isPlaying ? "Pause" : "Play"}
        </button>
        <span>Volume: {Math.round((state?.volume ?? 0) * 100)}%</span>
      </div>
    </div>
  );
}
```

### 3. `useMp4Player` (for progressive MP4s)

```tsx
import { useMp4Player } from "@playerkit/react";

function CustomMp4Player() {
  const { rootRef, videoRef, player, state } = useMp4Player({
    src: "https://example.com/video.mp4",
    autoPlay: true,
  });

  return (
    <div ref={rootRef} style={{ position: "relative" }}>
      <video ref={videoRef} style={{ width: "100%" }} />
      <div>
        <button onClick={() => player?.togglePlay()}>
          {state?.isPlaying ? "Pause" : "Play"}
        </button>
        <span>Speed: {state?.playbackRate}×</span>
        {state?.error && <p>Error: {state.error.message}</p>}
      </div>
    </div>
  );
}
```

---

## Using the Core Engine (Framework-Agnostic)

For vanilla JS, Vue, Svelte, or any non-React framework:

```ts
import { Player } from "@playerkit/core";

const video = document.querySelector("video")!;

const player = new Player({
  video,
  src: "https://example.com/stream.m3u8",
  autoPlay: true,
  live: {
    syncDuration: 5,
    lowLatency: false,
  },
});

// Subscribe to state changes
const unsub = player.subscribe((state) => {
  console.log("isPlaying:", state.isPlaying);
  console.log("isAtLiveEdge:", state.isAtLiveEdge);
  console.log("liveLatency:", state.liveLatency);
});

// Controls
player.play();
player.pause();
player.seek(120); // seek to 2:00
player.seekToLive(); // jump to live edge
player.setVolume(0.8);
player.setPlaybackRate(1.5);
player.setQuality("auto");

// Listen to events
player.on("error", (err) => {
  console.error(`[${err.category}]`, err.message);
});

// Cleanup
player.destroy();
unsub();
```

---

## Error Handling

React hooks expose `state?.error`. The Core HLS player also emits an `"error"` event. When available, `error.category` identifies the cause.

| Category  | Meaning                     |
| --------- | --------------------------- |
| `source`  | Bad URL, 404, empty src     |
| `auth`    | Token fetch failed, 401/403 |
| `network` | No internet, can't connect  |
| `server`  | 5xx from stream server      |
| `media`   | Browser can't decode format |
| `unknown` | Unclassified hls.js error   |

With React, render the error from the hook state so the message clears when playback recovers.

```tsx
import { useHlsPlayer } from "@playerkit/react";

function Video({ src }: { src: string }) {
  const { videoRef, state } = useHlsPlayer({ src });

  return (
    <>
      <video ref={videoRef} controls />
      {state?.error && <p role="alert">{state.error.message}</p>}
    </>
  );
}
```

---

## Keyboard Shortcuts

| Key     | Action                                |
| ------- | ------------------------------------- |
| `Space` | Play / Pause                          |
| `F`     | Toggle fullscreen                     |
| `M`     | Mute / Unmute                         |
| `← →`   | Seek backward / forward by `seekStep` |
| `↑ ↓`   | Volume up / down                      |
| `S`     | Toggle stretch / fit                  |

---

## Development

Use pnpm 10.28.0 from the repository root.

```bash
pnpm install
pnpm --filter "@playerkit/*" build

# Run either app, or use pnpm dev to start the whole workspace
pnpm --filter playground dev
pnpm --filter docs dev
```

Run `pnpm build` to build the full workspace and `pnpm lint` to run the app linters and package TypeScript checks.

## Repository guide

| Directory                                  | Contents                                                                      |
| ------------------------------------------ | ----------------------------------------------------------------------------- |
| [apps/playground](./apps/playground)       | Vite sandbox for testing streams and player options                           |
| [apps/docs](./apps/docs)                   | Next.js documentation site and [release notes](./apps/docs/content/changelog) |
| [packages/core/src](./packages/core/src)   | HLS, MP4, and YouTube engines, shared services, and types                     |
| [packages/react/src](./packages/react/src) | React components, hooks, and source detection                                 |
| [packages/ui/src](./packages/ui/src)       | Controls, themes, icons, and styles                                           |

## License

The three PlayerKit packages use the MIT license.
