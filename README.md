# Twimba

**Twimba** is a mini Twitter/X-style feed clone built with **HTML, CSS, and JavaScript (ES Modules)** as part of the **Scrimba Frontend Development Career Path**.
The project focuses on rendering UI from data, event delegation, and interactive state updates (likes, retweets, replies).

## 🎨 Preview

![Twimba preview](Twimba.gif)

---

## 🛠 Tech Stack

- HTML5
- CSS3
- JavaScript (ES Modules)
- Font Awesome (icons)
- Google Fonts (Roboto)
- UUID (via ESM import)

---

## ✨ Features

- Dynamic feed rendering from a data source (`tweetsData` in `data.js`)
- Post a new tweet from the textarea input (prepends to the feed)
- Like / unlike tweets with live count updates
- Retweet / un-retweet tweets with live count updates
- Show / hide replies per tweet
- Unique tweet identification using UUIDs
- Single document-level click listener (event delegation using `data-*` attributes)

---

## 📁 Project Structure

```text
.
├── index.html
├── index.css
├── index.js
├── data.js
└── images/
    ├── scrimbalogo.png
    ├── troll.jpg
    ├── musk.png
    ├── tcruise.png
    ├── chucknorris.jpeg
    ├── flower.png
    ├── overflow.png
    └── love.png
```

---

## ▶️ How to Run

This project uses **JavaScript modules** (`type="module"`) and imports from `data.js`, so it should be run with a local server.

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/twimba.git
   ```

2. Run a local server from the project root:

   **Option A: VS Code Live Server**

   **Option B: Python**

   ```bash
   python -m http.server 5500
   ```

3. Open:

   ```
   http://localhost:5500
   ```

---

## 📱 Layout Notes

- The layout is centered with a fixed content width (`290px`) for a clean, app-like feed view.
- Flexbox is used for aligning tweet content (profile image + text) and tweet action details.

---

## ♿ Accessibility

Current positives:

- Semantic landmarks (`header`, `main`)
- Real button element for posting a tweet

Suggested improvements (next iteration):

- Add `alt` text to profile images (currently images have no `alt` attribute)
- Add a visible or screen-reader-only label for the tweet textarea
- Use button elements for icon controls (or add `aria-label` + keyboard support)
- Improve focus styles for keyboard navigation (`:focus-visible`)

---

## 🎯 Learning Goals

This project was built to practice and demonstrate:

- Rendering HTML from JavaScript data
- Event delegation with `dataset` and a single click listener
- Updating UI state (likes/retweets) and re-rendering the feed
- Toggling UI sections (replies) with class manipulation
- Working with ES module imports (`import/export`)
- Using UUIDs for stable identifiers

---

## ⚠️ Current Limitations

- State is in-memory only (refresh resets tweets/likes/retweets)
- No persistence (LocalStorage / backend)
- Tweet input has no character counter or validation beyond “non-empty”
- Replies can be viewed/toggled, but there is no UI to add new replies

---

## 🚀 Future Improvements

Possible enhancements for future iterations:

- Persist feed state with **LocalStorage**
- Add a reply composer per tweet
- Add tweet character counter + validation
- Improve accessibility for the icon interactions (keyboard + ARIA)
- Add animations for like/retweet transitions
- Add theming with CSS variables (light/dark mode)

---

## 👤 Author

Created by **Federico Celia**  
🔗 https://www.linkedin.com/in/federico-celia-13b3851a8/

Frontend / Full‑Stack developer in progress — passionate about clean UI, accessibility, and maintainable CSS.

---

## 📄 License

This project is intended for learning and practice.

If you want to reuse the license style from your other repos, you can apply:

- **Creative Commons Attribution–NonCommercial 4.0 International (CC BY‑NC 4.0)**
  https://creativecommons.org/licenses/by-nc/4.0/
