# Проект: besit-order-form-page

## Структура проекта
```text
besit-order-form-page/
├── css/
│   ├── blocks/
│   │   ├── animation.css
│   │   ├── footer.css
│   │   ├── header.css
│   │   └── socials.css
│   ├── global/
│   │   ├── container.css
│   │   ├── fonts.css
│   │   ├── reboot.css
│   │   └── visually-hidden.css
│   ├── normalize.css
│   └── style.css
├── fonts/
├── images/
│   └── sprite/
└── order.html
```

## Содержимое файлов

### `order.html`
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <link rel="stylesheet" href="css/normalize.css">
  <link rel="stylesheet" href="css/style.css">
  <title>Оформление заказа — БЕСIT</title>
</head>
<body>
<header class="header">
  <div class="header__anim">
    <span class="header__green"></span>
    <div class="header__picture">
      <div class="header__image-big">
        <img class="header__img" src="images/devil.png" width="320" height="320"
             alt="Изображение фиолетового монстрика">
      </div>
    </div>
    <div class="header__cubes">
      <span class="header__cube"></span>
      <span class="header__cube"></span>
      <span class="header__cube"></span>
      <span class="header__cube"></span>
    </div>
  </div>
  <div class="header__wrapper">
    <div class="container">
      <div class="header__text">
        <div class="header__title-wrap">
          <p class="header__title"><span class="header__title-accent">Бес</span>it</p>
        </div>
        <div class="header__desc-wrap">
          <p class="header__description">Но решение готово</p>
        </div>
      </div>
    </div>
    <button class="header__burger" aria-label="Переключаетель меню">
      <svg class="header__burger-icon" width="40" height="40" aria-hidden="true">
        <use xlink:href="images/sprite.svg#icon-burger"></use>
      </svg>
    </button>
  </div>
</header>
<main>
  <!-- Оформление заказа -->
</main>

<!-- Подвал мы тоже сверстали, извините 😉 -->
<footer class="footer">
  <div class="container">
    <div class="footer__inner">
      <div class="footer__inner-info">
        <a class="footer__logo-link" href="#" aria-label="Переход на главную страницу">
          <svg class="footer__logo" width="145" height="40" aria-hidden="true">
            <use xlink:href="images/sprite.svg#logo"></use>
          </svg>
        </a>
        <div class="footer__copyright">
          <svg class="footer__copyright-icon" width="24" height="24" aria-hidden="true">
            <use xlink:href="images/sprite.svg#icon-copy"></use>
          </svg>
          <span class="footer__copyright-text">Все права защищены и&nbsp;принадлежат народу</span>
        </div>
      </div>
      <ul class="socials">
        <li class="socials__item">
          <a class="socials__link" href="#" aria-label="Ссылка на ВК">
            <svg class="socials__icon" width="19" height="11" aria-hidden="true">
              <use xlink:href="images/sprite.svg#icon-vk"></use>
            </svg>
          </a>
        </li>
        <li class="socials__item">
          <a class="socials__link" href="#" aria-label="Ссылка на Ютуб">
            <svg class="socials__icon" width="16" height="12" aria-hidden="true">
              <use xlink:href="images/sprite.svg#icon-youtube"></use>
            </svg>
          </a>
        </li>
        <li class="socials__item">
          <a class="socials__link" href="#" aria-label="Ссылка на ОК">
            <svg class="socials__icon" width="12" height="19" aria-hidden="true">
              <use xlink:href="images/sprite.svg#icon-ok"></use>
            </svg>
          </a>
        </li>
        <li class="socials__item">
          <a class="socials__link" href="#" aria-label="Ссылка на Телеграм">
            <svg class="socials__icon" width="17" height="15" aria-hidden="true">
              <use xlink:href="images/sprite.svg#icon-tg"></use>
            </svg>
          </a>
        </li>
      </ul>
    </div>
  </div>
</footer>
</body>
</html>

```

### `css/normalize.css`
```css
/*! normalize.css v8.0.1 | MIT License | github.com/necolas/normalize.css */

/* Document
  ========================================================================== */

/**
 * 1. Correct the line height in all browsers.
 * 2. Prevent adjustments of font size after orientation changes in iOS.
 */

html {
  line-height: 1.15; /* 1 */

  -webkit-text-size-adjust: 100%; /* 2 */
}

/* Sections
  ========================================================================== */

/**
* Remove the margin in all browsers.
*/

body {
  margin: 0;
}

/**
* Render the `main` element consistently in IE.
*/

main {
  display: block;
}

/**
* Correct the font size and margin on `h1` elements within `section` and
* `article` contexts in Chrome, Firefox, and Safari.
*/

h1 {
  margin: 0.67em 0;

  font-size: 2em;
}

/* Grouping content
  ========================================================================== */

/**
* 1. Add the correct box sizing in Firefox.
* 2. Show the overflow in Edge and IE.
*/

hr {
  box-sizing: content-box; /* 1 */
  height: 0; /* 1 */
  overflow: visible; /* 2 */
}

/**
* 1. Correct the inheritance and scaling of font size in all browsers.
* 2. Correct the odd `em` font sizing in all browsers.
*/

pre {
  font-size: 1em; /* 2 */
  font-family: monospace, monospace; /* 1 */
}

/* Text-level semantics
  ========================================================================== */

/**
* Remove the gray background on active links in IE 10.
*/

a {
  background-color: transparent;
}

/**
* 1. Remove the bottom border in Chrome 57-
* 2. Add the correct text decoration in Chrome, Edge, IE, Opera, and Safari.
*/

abbr[title] {
  text-decoration: underline; /* 2 */
  text-decoration: underline dotted; /* 2 */

  border-bottom: none; /* 1 */
}

/**
* Add the correct font weight in Chrome, Edge, and Safari.
*/

b,
strong {
  font-weight: bolder;
}

/**
* 1. Correct the inheritance and scaling of font size in all browsers.
* 2. Correct the odd `em` font sizing in all browsers.
*/

code,
kbd,
samp {
  font-size: 1em; /* 2 */
  font-family: monospace, monospace; /* 1 */
}

/**
* Add the correct font size in all browsers.
*/

small {
  font-size: 80%;
}

/**
* Prevent `sub` and `sup` elements from affecting the line height in
* all browsers.
*/

sub,
sup {
  position: relative;

  font-size: 75%;
  line-height: 0;
  vertical-align: baseline;
}

sub {
  bottom: -0.25em;
}

sup {
  top: -0.5em;
}

/* Embedded content
  ========================================================================== */

/**
* Remove the border on images inside links in IE 10.
*/

img {
  border-style: none;
}

/* Forms
  ========================================================================== */

/**
* 1. Change the font styles in all browsers.
* 2. Remove the margin in Firefox and Safari.
*/

button,
input,
optgroup,
select,
textarea {
  margin: 0; /* 2 */

  font-size: 100%; /* 1 */
  line-height: 1.15; /* 1 */
  font-family: inherit; /* 1 */
}

/**
* Show the overflow in IE.
* 1. Show the overflow in Edge.
*/

button,
input {
  /* 1 */
  overflow: visible;
}

/**
* Remove the inheritance of text transform in Edge, Firefox, and IE.
* 1. Remove the inheritance of text transform in Firefox.
*/

button,
select {
  /* 1 */
  text-transform: none;
}

/**
* Correct the inability to style clickable types in iOS and Safari.
*/

button,
[type="button"],
[type="reset"],
[type="submit"] {
  -webkit-appearance: button;
}

/**
* Remove the inner border and padding in Firefox.
*/

button::-moz-focus-inner,
[type="button"]::-moz-focus-inner,
[type="reset"]::-moz-focus-inner,
[type="submit"]::-moz-focus-inner {
  padding: 0;

  border-style: none;
}

/**
* Restore the focus styles unset by the previous rule.
*/

button:-moz-focusring,
[type="button"]:-moz-focusring,
[type="reset"]:-moz-focusring,
[type="submit"]:-moz-focusring {
  outline: 1px dotted ButtonText;
}

/**
* Correct the padding in Firefox.
*/

fieldset {
  padding: 0.35em 0.75em 0.625em;
}

/**
* 1. Correct the text wrapping in Edge and IE.
* 2. Correct the color inheritance from `fieldset` elements in IE.
* 3. Remove the padding so developers are not caught out when they zero out
*    `fieldset` elements in all browsers.
*/

legend {
  display: table; /* 1 */
  box-sizing: border-box; /* 1 */
  max-width: 100%; /* 1 */
  padding: 0; /* 3 */

  color: inherit; /* 2 */
  white-space: normal; /* 1 */
}

/**
* Add the correct vertical alignment in Chrome, Firefox, and Opera.
*/

progress {
  vertical-align: baseline;
}

/**
* Remove the default vertical scrollbar in IE 10+.
*/

textarea {
  overflow: auto;
}

/**
* 1. Add the correct box sizing in IE 10.
* 2. Remove the padding in IE 10.
*/

[type="checkbox"],
[type="radio"] {
  box-sizing: border-box; /* 1 */
  padding: 0; /* 2 */
}

/**
* Correct the cursor style of increment and decrement buttons in Chrome.
*/

[type="number"]::-webkit-inner-spin-button,
[type="number"]::-webkit-outer-spin-button {
  height: auto;
}

/**
* 1. Correct the odd appearance in Chrome and Safari.
* 2. Correct the outline style in Safari.
*/

[type="search"] {
  outline-offset: -2px; /* 2 */

  -webkit-appearance: textfield; /* 1 */
}

/**
* Remove the inner padding in Chrome and Safari on macOS.
*/

[type="search"]::-webkit-search-decoration {
  -webkit-appearance: none;
}

/**
* 1. Correct the inability to style clickable types in iOS and Safari.
* 2. Change font properties to `inherit` in Safari.
*/

::-webkit-file-upload-button {
  font: inherit; /* 2 */

  -webkit-appearance: button; /* 1 */
}

/* Interactive
  ========================================================================== */

/*
* Add the correct display in Edge, IE 10+, and Firefox.
*/

details {
  display: block;
}

/*
* Add the correct display in all browsers.
*/

summary {
  display: list-item;
}

/* Misc
  ========================================================================== */

/**
* Add the correct display in IE 10+.
*/

template {
  display: none;
}

/**
* Add the correct display in IE 10.
*/

[hidden] {
  display: none;
}

```

### `css/style.css`
```css
/* Global */
/* ------------------------------------ */
@import "global/fonts.css";
@import "global/reboot.css";
@import "global/container.css";
@import "global/visually-hidden.css";

/* Blocks */
/* ------------------------------------ */
@import "blocks/header.css";
@import "blocks/animation.css";
@import "blocks/footer.css";
@import "blocks/socials.css";

```

### `css/blocks/animation.css`
```css
@keyframes header-bg {
  0% {
    opacity: 0;
  }

  5%,
  15% {
    opacity: 1;
  }

  20% {
    opacity: 0;
  }

  25%,
  35% {
    opacity: 1;
  }

  40% {
    opacity: 0;
  }

  45%,
  55% {
    opacity: 1;
  }

  60% {
    opacity: 0;
  }

  65%,
  75%  {
    opacity: 1;
  }

  80% {
    opacity: 0;
  }

  85%,
  100% {
    opacity: 1;
  }
}

@keyframes black-cube-1 {
  0% {
    opacity: 0;
  }

  100% {
    opacity: 1;
  }
}

@keyframes anim-block {
  0% {
    opacity: 1;
  }

  50% {
    opacity: 0;
  }

  100% {
    opacity: 1;
  }
}

@keyframes devil-img {
  0% {
    opacity: 0;
  }

  100% {
    opacity: 1;
  }
}

@keyframes image-big {
  0%,
  100% {
    transform: scale(1) translate(0, 0) rotate(0deg);
  }

  20%,
  30%,
  40%,
  50%,
  60%,
  70%,
  80% {
    transform: scale(1.4) translate(0px, 0px) rotate(0deg);
  }

  25%,
  45%,
  65%,
  85% {
    transform: scale(1.4) translate(-5px, -5px) rotate(-5deg);
  }

  35%,
  55%,
  75% {
    transform: scale(1.4) translate(5px, 5px) rotate(5deg);
  }

  90% {
    transform: scale(1.3) translate(0px, 0px) rotate(0deg);
  }
}

@keyframes devil-move {
  0% {
    transform: translate(0, 0) rotate(0) scale(1);
  }

  10% {
    transform: translate(100px, 50px) rotate(-10deg) scale(1.02);
  }

  20% {
    transform: translate(200px, 0px) rotate(5deg) scale(0.90);
  }

  30% {
    transform: translate(250px, -80px) rotate(-20deg) scale(1.1);
  }

  40% {
    transform: translate(300px, -150px) rotate(0deg) scale(1);
  }

  50% {
    transform: translate(320px, -80px) rotate(15deg) scale(1.2);
  }

  60% {
    transform: translate(250px, -20px) rotate(0deg) scale(0.9);
  }

  70% {
    transform: translate(180px, 20px) rotate(-5deg) scale(1);
  }

  80% {
    transform: translate(100px, 50px) rotate(0deg) scale(1);
  }

  90% {
    transform: translate(50px, 30px) rotate(4deg) scale(1);
  }

  100% {
    transform: translate(0, 0) rotate(0) scale(1);
  }
}

@keyframes title {
  0% {
    transform: translateY(100%);
  }

  100% {
    transform: translateY(0);
  }
}

```

### `css/blocks/footer.css`
```css
.footer {
  padding: 40px 0;
  background-color: rgba(255, 255, 255, 0.15);
}

.footer__inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footer__inner-info {
  display: flex;
  align-items: center;
  gap: 24px;
}

.footer__copyright {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 166px;
}

.footer__copyright-icon {
  flex-shrink: 0;
  pointer-events: none;
}

.footer__copyright-text {
  font-size: 12px;
  line-height: 14px;
  color: rgba(255, 255, 255, 0.5);
}


```

### `css/blocks/header.css`
```css
.header {
  position: relative;
  overflow: hidden;
}

.header__anim {
  position: absolute;
  right: 0;
  top: 0;
  width: 50%;
  height: 100%;
  animation: anim-block 2s steps(1) alternate 5s forwards;
  overflow: hidden;
}

.header__green {
  height: 100%;
  width: 100%;
  position: absolute;
  top: -1px;
  left: 0;
  background-color: rgba(135, 242, 154, 1);
  animation: header-bg 6s steps(4) alternate 0.5s forwards;
  opacity: 0;
}

.header__cubes {
  position: absolute;
  top: 0;
  left: -1px;
  height: 100%;
  width: 100%;
}

.header__cube {
  background-color: #121C25;
  position: absolute;
  bottom: -1px;
  left: 0;
  opacity: 0;
}

.header__cube:nth-child(1) {
  height: 285px;
  width: 35px;
  animation: black-cube-1 0.2s 1.7s linear alternate forwards;
}

.header__cube:nth-child(2) {
  height: 125px;
  width: 120px;
  left: 34px;
  animation: black-cube-1 0.2s 2.9s linear alternate forwards;
}

.header__cube:nth-child(3) {
  height: 60px;
  width: 200px;
  left: 153px;
  animation: black-cube-1 0.2s 4.1s linear alternate forwards;
}

.header__cube:nth-child(4) {
  height: 40px;
  width: 105px;
  left: 350px;
  animation: black-cube-1 0.2s 5.3s linear alternate forwards;
}

.header__picture {
  position: absolute;
  bottom: 0;
  left: 0;
  animation: devil-move 10s 10.2s linear infinite;
}

.header__image-big {
  animation: image-big 2s 8s ease-out alternate forwards;
}

.header__img {
  opacity: 0;
  animation: devil-img 0.2s 6s steps(1) alternate forwards;
}

.header__wrapper {
  display: flex;
  align-items: center;
  min-height: 388px;
}

.header__text {
  background-color: #121C25;
  width: 580px;
  padding: 172px 0 20px;
  position: relative;
}

.header__title-wrap {
  overflow: hidden;
  margin: 0 0 24px 0;
}

.header__title {
  margin: 0;
  font-size: 84px;
  font-family: "Press Start 2P", "Arial", sans-serif;
  font-weight: 400;
  line-height: 84px;
  color: #FFFFFF;
  text-transform: uppercase;
  transform: translateY(100%);
  animation: title 1s 0.3s steps(5) alternate forwards;
}

.header__title-accent {
  color: #87F29A;
}

.header__desc-wrap {
  overflow: hidden;
}

.header__description {
  transform: translateY(100%);
  animation: title 1s 0.7s steps(5) alternate forwards;
  margin: 0;
  font-size: 22px;
  line-height: 32px;
}

.header__burger {
  position: fixed;
  top: 32px;
  right: 32px;
  display: flex;
  justify-content: center;
  align-items: center;
  width: 64px;
  height: 64px;
  padding: 0;
  background-color: transparent;
  border: none;
  cursor: pointer;
}

```

### `css/blocks/socials.css`
```css
.socials {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 24px;
  max-width: 400px;
  margin: 0;
  padding: 0;
  list-style-type: none;
}

.socials__link {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 36px;
  height: 36px;
  border: 1px solid rgba(255, 255, 255, 0.8);
  border-radius: 8px;
}
```

### `css/global/container.css`
```css
.container {
  max-width: 1240px;
  margin: 0 auto;
  padding: 0 20px;
  width: 100%;
}

```

### `css/global/fonts.css`
```css
@font-face {
  font-family: "Press Start 2P";
  src: url("../../fonts/PressStart2P-Regular.woff2") format("woff2"),
    url("../../fonts/PressStart2P-Regular.woff") format("woff");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Play";
  src: url("../../fonts/Play-Regular.woff2") format("woff2"),
    url("../../fonts/Play-Regular.woff") format("woff");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Play";
  src: url("../../fonts/Play-Bold.woff2") format("woff2"),
    url("../../fonts/Play-Bold.woff") format("woff");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

```

### `css/global/reboot.css`
```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
  font-family: "Play", "Arial", sans-serif;
  font-weight: 400;
  color: rgba(255, 255, 255, 0.8);
  background-color: #121C25;
}

img {
  display: block;
  max-width: 100%;
  height: auto;
  object-fit: cover;
}

a {
  color: inherit;
  text-decoration: none;
}

textarea {
  resize: none;
}

```

### `css/global/visually-hidden.css`
```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  white-space: nowrap;
  border: 0;
  clip: rect(0 0 0 0);
  clip-path: inset(100%);
}

```
