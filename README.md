# Text Encryptor

**A web page that encrypts and decrypts text by swapping vowels for fixed syllables.** Built for the Alura
Latam programming challenge, to practice string handling and the DOM in plain JavaScript.

> A learning project. The cipher is a substitution anyone can reverse: it hides nothing.

## How it works

Encryption replaces each vowel, in this order: `e` → `enter`, `i` → `imes`, `a` → `ai`, `o` → `ober`,
`u` → `ufat`. Decryption replaces the syllables back, also in order. The order matters: `e` goes first so
the `e` inside `ober` is never touched again.

The input accepts only lowercase letters and spaces, with no accents, and a button copies the result to
the clipboard.

## Run it

No build and no dependencies: open `index.html` in a browser.

## Project layout

```
index.html       The page
src/script.js    The cipher, input validation and the copy button
src/style.css    Styles, responsive
icon/            SVG icons
```

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/seal-dark.svg" />
  <img src="docs/img/seal-light.svg" alt="Seal: Text Encryptor, handbuilt by Ymid, HTML, CSS, JavaScript, Alura Latam challenge, 2024. Serial: hecho a mano becomes henterchober ai mainober" width="880" />
</picture>

<sub>The serial is the page's own cipher at work: `vowelReplacement("hecho a mano")`, Spanish for
"handmade", run from `src/script.js`.
Each tick of the ring is a letter; the wine ones are those the cipher adds. By [Ymid Ortega](https://github.com/YmidOrtega).</sub>
