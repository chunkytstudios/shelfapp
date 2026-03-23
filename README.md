# shelfapp
a multimedia tracker


# 📚 The Shelf — Personal Media Tracker

A self-contained, single-file media tracker for books, comics, movies, TV shows, and video games. No accounts, no backend, no dependencies — just open the HTML file and start tracking.

---

## Features

- **5 media types** — Books, Comics, Movies, TV Shows, Video Games
- **Cover images** — Upload a JPG or PNG; auto-cropped to a uniform 2:3 ratio across all entries
- **Rating system** — Rate anything from 1–10 with a half-point slider
- **Classification tags** — Filter and tag entries by:
  - Pacing: Fast / Neutral / Slow
  - Story Complexity: Simple / Neutral / Complex
  - Tone: Light / Neutral / Dark
- **Critical thinking prompts** — Dedicated fields for:
  - Overall message / theme
  - Authorial or directorial intent
  - Subtext & symbolism
  - Emotional response
  - Critique & standout elements
  - Personal notes
- **Filtering & search** — Filter by type, pacing, complexity, tone, and rating tier; full-text search across all fields
- **Grid and list views** — Toggle between a cover-art grid and a compact list
- **Persistent storage** — All data saves automatically in the browser between sessions
- **JSON export** — Download a full backup of your data anytime
- **Mobile-friendly** — Responsive layout with a bottom navigation bar, slide-up sheets, and touch-optimized controls

---

## Getting Started

No installation required.

1. Download `media-tracker.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)
3. Start adding entries

That's it.

---

## Usage

### Adding an Entry
Click **+ Add** in the top right. Fill in the title and type (required), then optionally add a cover image, genre, creator, rating, classifications, and your critical thinking notes. Hit **Save Entry**.

### Uploading a Cover
In the add/edit form, tap the image upload area or drag and drop a JPG or PNG file onto it. The image is automatically cropped and resized to 300×450px (2:3 ratio) so every card looks uniform.

### Filtering
- On **desktop**: use the left sidebar to filter by media type, pacing, complexity, tone, or rating range
- On **mobile**: use the bottom nav bar to filter by type, and the ☰ button for additional filters

### Editing or Deleting
Hover a card (desktop) or open the detail view (mobile) to access edit and delete buttons.

### Exporting Your Data
Click the **⬇** button in the header to download a full JSON backup of all your entries, including cover images.

---

## Deploying / Sharing

Since this is a single HTML file, there are several easy ways to share it:

**Host it as a website (free)**
Upload `media-tracker.html` to [Netlify Drop](https://app.netlify.com/drop), [GitHub Pages](https://pages.github.com/), or any static host. Anyone with the link can use their own private copy — data stays in their own browser.

**Turn it into a PWA**
With a small `manifest.json` and service worker added, this can be installed to a phone's home screen and work fully offline. Opens and behaves like a native app.

**Package for Android (Google Play)**
Use [Capacitor](https://capacitorjs.com/) or a Trusted Web Activity (TWA) to wrap it as an Android APK. Requires a Google Play Developer account ($25 one-time fee).

---

## Browser Compatibility

| Browser | Support |
|---|---|
| Chrome / Edge 90+ | ✅ Full |
| Firefox 90+ | ✅ Full |
| Safari 15+ | ✅ Full |
| Mobile Chrome (Android) | ✅ Full |
| Mobile Safari (iOS) | ✅ Full |

---

## Privacy

Everything stays on your device. No data is sent anywhere, no analytics, no accounts. Cover images are stored as base64 in your browser's local storage alongside your other entry data.

---

## License

MIT — do whatever you want with it.
