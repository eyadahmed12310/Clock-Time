# Clock Time

An interactive ASCII koi pond clock and ambient screensaver built with vanilla JavaScript and HTML5 Canvas. Features a live mosaic-grid clock, interactive koi fish, multiple water themes, and built-in background lo-fi music.

**Live Demo:** [clock-time-one.vercel.app](https://clock-time-one.vercel.app/)

---

## Features

* **Live Mosaic Clock:** Renders the current time, weekday, and date in crisp character cells that subtly pick up the colors of the koi swimming underneath.
* **Interactive Koi Pond:**
  * **Left-Click / Tap:** A cat paw reaches into the water, splashing ripples and scattering nearby fish before curious koi swim back to look.
  * **Right-Click / Hold:** Drops floating fish food pellets that individual koi swim over to eat.
* **Three Water Themes:** Switch smoothly between **Pond** (`pond`), **Black** (`black`), and **Light** (`light`) modes with a radial ripple transition.
* **Built-In Background Music:** Toggle ambient lo-fi music directly from the bottom bar or with a single keypress.
* **Zero Dependencies:** Pure HTML, CSS, and vanilla JavaScript with no external frameworks.

---

## Controls & Shortcuts

| Action | Control |
| :--- | :--- |
| **Cat Paw Splash** | `Left-Click` or `Tap` |
| **Feed Koi** | `Right-Click` or `Hold` |
| **Switch Water Theme** | `1`, `2`, `3`, or `T` |
| **Pause / Resume** | `Space` |
| **Toggle Music** | `M` |
| **Fullscreen** | `F` |

---

## URL Parameters

Customize the display directly through the URL (great for wallpapers or stream screens):

* `?theme=pond` | `black` | `light` — Force a specific water theme on load.
* `?title=Your%20Text&tag=Subtitle` — Replace the live clock with custom text.
* `?ui=0` — Hide the bottom control bar for a clean wallpaper or OBS browser source.

---

## Credits

* **Modified & Customized by:** [Brohack (`eyadahmed12310`)](https://github.com/eyadahmed12310) — Added the live clock, background music toggle, and Vercel deployment.
* **Original Simulation:** Based on **[ pursurer Who IS The Creator](https://github.com/pursurer/ascii-koi)** (MIT License).
