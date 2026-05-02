# 🎵 Spotify Clone

A fully functional Spotify web clone built with **React JS** (via CDN + Babel), featuring real audio playback, Hindi & English songs, playlists, liked songs, search, and a pixel-perfect Spotify UI — all in a single self-contained HTML file.

---

## 🚀 Getting Started

No installation or build step needed.

1. Download `spotify-clone.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)
3. That's it — everything is embedded inside the file

> **Note:** All assets (images, icons, MP3 audio) are embedded as Base64 inside the file, so it works completely offline with no internet connection required.

---

## 🎯 Features

### 🎵 Music Player
- Real audio playback using embedded MP3 files
- Play / Pause toggle
- Previous & Next track navigation
- Seekable progress bar with current time and duration
- Volume control slider
- **Shuffle mode** — plays a random next track
- **Loop/Repeat mode** — replays the current track on end
- Animated equalizer bars on the now-playing track

### 📚 Library & Playlists
- 8 curated playlists in the sidebar (Top 50 Global, Bollywood Hits, Party Anthems, Arijit Singh Best, etc.)
- Click any playlist to open its full page with a gradient hero header
- Liked Songs playlist — heart any song to save it, view all liked songs in one place

### 🎤 Song Catalogue — 16 Tracks
**English:**
- Blinding Lights — The Weeknd
- Shape of You — Ed Sheeran
- Uptown Funk — Bruno Mars
- Levitating — Dua Lipa
- Stay — Justin Bieber
- Good 4 U — Olivia Rodrigo
- Photograph — Ed Sheeran

**Hindi (Bollywood):**
- Kesariya — Arijit Singh
- Raataan Lambiyan — Jubin Nautiyal
- Tum Hi Ho — Arijit Singh
- Ek Tha Tiger — Sohail Sen
- Besharam Rang — Shilpa Rao
- Jhoome Jo Pathaan — Arijit Singh
- Apna Bana Le — Arijit Singh
- Deva Deva — Arijit Singh
- Hawa Banke — Darshan Raval

### 🔍 Search
- Live search bar filters songs by name, artist, or album as you type
- Browse All section shows genre cards (Bollywood, Pop, Hip-Hop, Indie, etc.)
- Results display in a clean track list with album art

### 👤 Profile
- Profile page accessible from the top-right dropdown
- Displays display name, email, date of birth, gender, and plan
- **Edit Profile** modal to update your display name
- Shows liked song count and playlist count
- Upgrade to Premium button

### 🏠 Home Page
- Time-aware greeting (Good morning / Good afternoon / Good evening)
- Quick-access grid of playlists at the top
- Featured Charts section
- Hindi Hits section
- Today's Biggest Hits section
- Hover play buttons on every card

---

## 🖥️ Tech Stack

| Technology | Usage |
|---|---|
| React 18 | UI components and state management |
| Babel Standalone | In-browser JSX transpilation |
| HTML5 Audio API | Real audio playback |
| CSS3 | Animations, gradients, responsive layout |
| localStorage | User session and account persistence |
| Base64 | Embedded assets (images + audio) |

> No Node.js, no npm, no bundler — runs entirely in the browser.

---

## 📁 Project Structure

```
spotify-clone.html          ← Entire app in one file
│
├── <style>                 ← All CSS (responsive, Spotify design system)
├── <script> ASSETS         ← Base64-encoded images and MP3s
└── <script type="text/babel">
    ├── SONGS[]             ← Song catalogue (16 tracks)
    ├── PLS[]               ← Playlist definitions (8 playlists)
    ├── GENRES[]            ← Genre cards for Search page
    ├── Components
    │   ├── App             ← Root, manages all state
    │   ├── Sidebar         ← Nav + library panel
    │   ├── TopBar          ← Navigation arrows + profile dropdown
    │   ├── Player          ← Bottom audio player bar
    │   ├── Home            ← Home page view
    │   ├── Search          ← Search + genre browse
    │   ├── Playlist        ← Playlist / album view
    │   ├── Liked           ← Liked Songs page
    │   └── ProfilePage     ← User profile + edit modal
    └── Icons (I.*)         ← SVG icon components
```

---

## 📱 Responsive Breakpoints

| Breakpoint | Behaviour |
|---|---|
| > 900px | Full sidebar with labels, all player controls visible |
| ≤ 900px | Sidebar collapses to icon-only (72px), album column hidden in tracklist |
| ≤ 600px | 2-column card grid, album hero stacks vertically, player right controls hidden |
| ≤ 400px | Single-column greet grid, compact layout throughout |

---

## 🎨 Design System

The UI follows Spotify's exact design language:

- **Background:** `#121212`
- **Sidebar:** `#000000`
- **Cards:** `#181818` → hover `#282828`
- **Green accent:** `#1db954` → hover `#1ed760`
- **Text:** `#ffffff` primary · `#a7a7a7` secondary · `#535353` muted
- Gradient playlist headers with per-playlist accent colour
- Animated equalizer bars on active track (SVG `<animate>`)
- Hover-reveal play FAB on cards with slide-up transition
- Sticky topbar that gains a backdrop blur on scroll

---

## ⌨️ Usage Tips

| Action | How |
|---|---|
| Play a song | Click any card or double-click a track row |
| Pause / Resume | Click the play button in the bottom player |
| Skip track | Click ⏮ / ⏭ in the player |
| Seek | Click anywhere on the progress bar |
| Adjust volume | Click on the volume bar |
| Like a song | Click ♥ next to the now-playing info |
| Shuffle | Click the shuffle icon (turns green when active) |
| Repeat | Click the loop icon (turns green when active) |
| Open playlist | Click any playlist in the sidebar or home grid |
| View profile | Click your name/avatar → Profile |
| Edit name | Profile page → Edit profile |
| Search | Click Search in the sidebar, start typing |

---

## 🔧 Customisation

### Adding Songs
Find the `SONGS` array in the script and add a new entry:
```js
{
  id: 16,
  name: "Song Title",
  artist: "Artist Name",
  image: ASSETS["img1_jpg"],      // use any available image key
  file: ASSETS["song1_mp3"],      // use any available audio key
  album: "Album Name",
  dur: "3:45",
  lang: "EN"                      // "EN" or "HI"
}
```

### Adding a Playlist
Find the `PLS` array and add:
```js
{
  id: "p9",
  name: "My Playlist",
  img: ASSETS["img5_jpg"],
  desc: "Playlist description",
  gc: "#1a3a2a",                  // gradient colour for the hero header
  songs: [0, 1, 2, 3]            // array of song IDs
}
```

### Swapping Audio
Replace the Base64 strings in the `ASSETS` object at the top of the file. Each MP3 must be Base64-encoded:
```bash
base64 -i mysong.mp3 | tr -d '\n'
```
Then replace the value of `"song1_mp3"` (or add a new key).

---

## 🌐 Browser Compatibility

| Browser | Status |
|---|---|
| Chrome 90+ | ✅ Full support |
| Firefox 88+ | ✅ Full support |
| Edge 90+ | ✅ Full support |
| Safari 14+ | ✅ Full support |
| Mobile Chrome | ✅ Responsive layout |
| Mobile Safari | ✅ Responsive layout |

> Babel transpiles JSX at runtime — no build step means slightly slower first load (~1–2s), after which everything is instant.

---

## 📝 Notes

- Audio playback may require a user interaction first (browser autoplay policy). Clicking play manually on first load resolves this.
- The file is ~14 MB due to embedded Base64 assets. This is expected and normal for a fully self-contained app.
- All user data (accounts, liked songs) is stored in the browser's `localStorage` — clearing browser data will reset it.

---

##  Credits

Built as a Spotify UI clone for educational purposes. All song names and artist names are used for labelling only — the audio tracks are sample/demo files. Spotify™ is a trademark of Spotify AB.
