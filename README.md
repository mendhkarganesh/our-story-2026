# For Bubu ❤️

A mobile-first, romantic apology website: **Love → Apology → Our Memories → Hope → A Lifetime Together.**

Plain HTML, CSS and vanilla JavaScript. No backend, no frameworks, no paid services, no CDN — fonts are self-hosted. It works on GitHub Pages as-is.

```
GitHubio/
├── index.html          Page structure and all text
├── css/style.css       Design, animations, story viewer styles
├── js/script.js        Story viewer + page interactions (edit CONFIG at the top)
├── fonts/              Self-hosted Cormorant Garamond + Great Vibes (latin subset)
├── Images/             Your original photographs (never modified by the site)
└── README.md
```

## Run locally

The simplest way is to double-click `index.html` — it works from `file://`.

For the most accurate result (same as GitHub Pages), serve the folder instead:

```powershell
cd C:\Accenture\MyScripts\GitHubio
npx serve .            # or: python -m http.server 8000
```

Then open the printed address (for example `http://localhost:3000`). To see it as Bubu will, open it on your phone using your computer's local network address, or use your browser's device toolbar.

## The memory viewer

| Action | What it does |
| --- | --- |
| Tap right side | Next photo / chapter |
| Tap left third | Previous photo (replay) |
| Swipe left / right | Next / previous |
| Press and hold | Pause (release to resume) |
| Swipe down, ✕, `Esc`, or browser Back | Close |
| ⏸ button, `Space` | Pause / resume |
| `←` `→` keys | Previous / next (desktop) |

Each photo shows for 5 seconds. A chapter with two photos plays both in sequence (two progress bars). After the last photo the viewer closes and glides to the final message.

Photos are always shown **complete and un-stretched** (`object-fit: contain`, with the EXIF rotation respected). A blurred copy of the same photo fills the unused space. Photos are loaded only when needed (the current one and the next one), and your originals are never altered.

## Add or replace photographs

1. Copy the new photo into the `Images/` folder. Keep the filename simple. Names are **case-sensitive on GitHub Pages** (`Photo.JPG` ≠ `photo.jpg`), so the filename in the config must match exactly.
2. Open `js/script.js` and edit the `CONFIG.chapters` list at the top.
3. To **replace** a photo, either overwrite the file keeping the same name, or change the `file` value in the config.

## Update the photo-to-month mapping

Everything is in one place — the `CONFIG` object at the top of `js/script.js`:

```js
{
  label: 'Month 05',
  title: 'My Favourite Smile',
  when: 'September',
  photos: [
    { file: 'Month5sep.jpg',  alt: 'A memory from September, with my favourite smile' },
    { file: 'Month5sep2.jpg', alt: 'Another memory from September' },
  ],
},
```

- `label` + `title` form the caption shown on screen: **Month 05 – My Favourite Smile**.
- `when` is the small line under the caption.
- `photos` can hold any number of photos; the progress bars adjust automatically.
- Optional `note: 'Our first trip'` on a photo replaces the small line under the caption.
- `alt` describes the photo for screen readers.
- Other settings: `storyDurationMs` (default `5000`), `imageDir`, `swipeThresholdPx`, `holdDelayMs`.

### Current mapping

| Chapter | Caption | File(s) | Size (as displayed) |
| --- | --- | --- | --- |
| 1 | Month 01 – The Beginning | `Month1may.JPG` | 4672 × 7008 (stored 7008 × 4672 + EXIF rotation) |
| 2 | Month 02 – Getting Closer | `Month2Jun.jpg` | 2296 × 4080 |
| 3 | Month 03 – Little Moments | `Month3Jul.jpg` | 1836 × 3264 |
| 4 | Month 04 – More Memories | `Month4aug.jpg` | 2296 × 4080 |
| 5 | Month 05 – My Favourite Smile | `Month5sep.jpg`, `Month5sep2.jpg` | 2296 × 4080, 1728 × 2304 |
| 6 | Month 06 – Us, Always | `Month6oct.jpg`, `Month6oct(1).jpg` | 2304 × 4096 each |

> **Tip — page speed:** `Month1may.JPG` is about 19 MB, which is slow on mobile data. The site does not touch your originals, but consider keeping an optimised copy (about 2000 px on the long side, roughly 500 KB) for the website and updating the filename in the config.

## Deploy with GitHub Pages

1. Create a new GitHub repository and upload the contents of this folder (`index.html`, `css/`, `js/`, `fonts/`, `Images/`, `README.md`) to the **root** of the repository.
2. On GitHub open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`. Send that link to Bubu.

All paths are relative, so it works under the `/<repository-name>/` sub-path without changes.

### Privacy

GitHub Pages sites are public to anyone with the link, and the repository contents (including photos) are public on free accounts. Choose a non-obvious repository name and share the link only with Bubu. The page also carries `noindex` and a strict Content-Security-Policy, and it loads nothing from third parties.

## Accessibility and motion

- Keyboard accessible with visible focus; the viewer is a labelled modal dialog with prev/next/pause/close buttons.
- Respects `prefers-reduced-motion` (floating hearts and transitions are disabled).
- Story timers stop when the viewer closes or the browser tab is hidden.
- A missing photo shows a gentle placeholder instead of breaking the story.
