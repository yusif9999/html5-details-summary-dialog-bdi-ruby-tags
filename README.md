# HTML5 `<details>`, `<summary>`, `<dialog>`, `<bdi>` & `<ruby>`

A practice project that uses these HTML5 elements in a realistic page: a lesson page from **NihonGo**, a fictional Japanese learning platform.

Built with **HTML5 and CSS only**, no JavaScript.

🔗 **Live Demo:** [yusif9999.github.io/html5-details-summary-dialog-bdi-ruby-tags](https://yusif9999.github.io/html5-details-summary-dialog-bdi-ruby-tags/)

---

## 🏷️ The Elements

### `<details>` + `<summary>`: grammar notes that open and close

The grammar card has two collapsible notes. The browser handles opening and closing, so no JavaScript is needed.

```html
<details>
    <summary>How is it used?</summary>
    <p>...</p>
</details>
```

An open note gets a different background with the `details[open]` attribute selector.

### `<ruby>`, `<rt>`, `<rp>`: readings above kanji

`<rt>` places the reading above the character. `<rp>` holds fallback text that only appears in browsers without ruby support.

```html
<ruby>
    友達
    <rt>ともだち</rt>
</ruby>
```

### `<bdi>`: names in right-to-left scripts

The leaderboard mixes Latin, Arabic and Persian names. `<bdi>` isolates each name, so its direction does not affect the score next to it.

```html
<li>
    <bdi>محمد علي</bdi>
    – 1185 XP
</li>
```

### `<dialog>`: streak notification

The `open` attribute makes the dialog visible without JavaScript, and `position: fixed` keeps it in the bottom-right corner.

```html
<dialog open>
    <strong>4-day streak!</strong>
    Keep it up.
</dialog>
```

---

## ✨ About the Page

| Section | What it shows |
|---|---|
| **Header** | Logo, navigation and a pure CSS dropdown under *Languages* |
| **Unit 3 – Family** | Unit progress (`progress`), weekly goal (`meter`) and last study date (`time`) |
| **New Words** | A zebra-striped table with kanji, readings and meanings |
| **Possessive particle: の** | Two collapsible notes with a `figure` and example sentences |
| **Exercise** | A small form with a text field, a select box and focus styles |
| **Unit 3 Lessons** | Lessons numbered with a CSS counter; locked lessons are faded |
| **Footer** | Weekly leaderboard, also numbered with a CSS counter |

The exercise form is for layout and styling practice only. It does not check the answer.

---

## 🛠️ Built With

- **HTML5:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer` and the elements above
- **CSS3:** float layout, positioning, counters, pseudo-classes, media queries and native CSS nesting
- **[Font Awesome 7](https://fontawesome.com/):** icons

---

## 📁 Project Structure

```
html5-details-summary-dialog-bdi-ruby-tags/
├── img/
│   └── ffffff.svg   # Image used in the grammar note
├── index.html       # Page markup
├── style.css        # All styles
└── README.md
```

---

## 🚀 Getting Started

No installation or build step needed.

**1. Clone the repository**

```bash
git clone https://github.com/yusif9999/html5-details-summary-dialog-bdi-ruby-tags.git
```

**2. Go into the folder**

```bash
cd html5-details-summary-dialog-bdi-ruby-tags
```

**3. Open `index.html` in any modern browser.**

> An internet connection is needed for the icons, because Font Awesome loads from a CDN.

---

## 📚 Lessons Learned

| Problem | Cause | Fix |
|---|---|---|
| The dropdown lost its rounded corners on hover | The link's background covered the corners of the menu | `overflow: hidden` on the menu |
| The menu spilled out of the header on mobile | The header had a fixed height of `64px` | `height: auto` inside the media query |
| `position: static` had no effect on the mobile dropdown | The desktop selector was more specific | Used an equally specific selector in the media query |
| The grammar image overflowed its card on mobile | The image kept its original width of `480px` | `width: 100%` on the image |

---

## 🔮 Possible Improvements

- [ ] Use an `<h1>` for the page title
- [ ] Put parentheses in `<rp>`, so the fallback reads 母(はは)
- [ ] Match the `<meter>` value to the "4 of 7 days" text
- [ ] Keep the input size the same on `:focus` by changing `border-color` instead of removing the border
- [ ] Style the cards with their own classes instead of `:nth-child()`
- [ ] Check the exercise answer and close the dialog with JavaScript

---

## 👤 Author

**yusif9999**

- GitHub: [@yusif9999](https://github.com/yusif9999)

Built as a practice project while learning HTML5 and CSS. If you like it, feel free to give the repo a ⭐!

*NihonGo and the people on the leaderboard are fictional and were created for practice purposes only.*
