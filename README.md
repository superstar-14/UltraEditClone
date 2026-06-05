A front-end clone of the [UltraEdit](https://www.ultraedit.com) website's Windows download page, built with pure HTML and CSS , no frameworks, no libraries.

> It's a pixel-faithful recreation of the UltraEdit download page, including the sticky navigation header, language download cards, and newsletter subscription section.

- **Sticky Header** — The promotional banner and navigation bar stay pinned to the top of the viewport as you scroll, using `position: sticky` without breaking any layout.
- **Language Download Cards** — A 3-column CSS Grid showcasing download links for 10 languages (English, Deutsch, Italiano, Español, Français, Português, 日本語, 한국어, 华语, 華語) with SHA256 hashes.
- **Navigation Bar** — Logo, nav links, Download button, language selector, and search button — all laid out faithfully.
- **Download Section** — Includes version info, Mac/Linux download banner, and a promotional download strip.
- **Newsletter Signup** — A "Join the UltraEdit newsletter" section with a dark-themed email subscription card.
- **No Horizontal Scroll** — Clean horizontal overflow handling using `overflow-x: clip` which preserves sticky positioning.

---

## 🗂️ Project Structure

```
UltraEdit Clone/
├── index.html        # Main HTML page
├── style.css         # All styling (vanilla CSS)
├── UE-logo.svg       # UltraEdit logo
├── UE.png            # UltraEdit app icon
└── Windows Logo.svg  # Windows logo used in the heading


| Technology | Purpose |
|---|---|
| HTML5 | Page structure and semantic markup |
| CSS3 | Styling, Grid layout, Flexbox, Sticky positioning |


## Running Locally

Since this is a pure static site, just open it in your browser:

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/ultraedit-clone.git
   ```

2. Open `index.html` in any modern browser:
   ```bash
   # On Windows
   start index.html

   # Or just double-click index.html in File Explorer
   ```

No build step or server required.

---

## 📌 Key CSS Techniques Used

- **`position: sticky`** on `.buy` (top: 0) and `.image` (top: 46px) to stack two headers that stay pinned during scroll.
- **`overflow-x: clip`** on `body` to eliminate horizontal scrollbar without disrupting sticky elements (unlike `overflow: hidden`).
- **CSS Grid** (`grid-template-columns: 1fr 1fr 1fr`) for the language card layout.
- **Flexbox** throughout for nav, cards, banners, and the newsletter form.
- **`z-index: 1000`** on sticky headers to ensure they render above all other page content.

---

## 🤝 Contributing

Pull requests are welcome! If you spot something that doesn't match the original UltraEdit site or want to improve the code quality, feel free to open an issue or PR.

---

## 📄 License

This project is for **educational purposes only** and is not affiliated with or endorsed by IDM Computer Solutions (makers of UltraEdit). All UltraEdit branding, logos, and trademarks belong to their respective owners.
