<div align="center">

# Party

### One-page event landing page with a jQuery side menu, accordion, countdown and contact form

A practice landing page for a party event, from my 2022 front-end training. It covers the classic jQuery interactions: an off-canvas menu, a "singers" accordion, a live countdown timer and a character counter on the message box.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![jQuery](https://img.shields.io/badge/jQuery-3.6.1-0769AD?logo=jquery&logoColor=white)](https://jquery.com)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.2-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![Font Awesome](https://img.shields.io/badge/Font_Awesome-6.1-528DD7?logo=fontawesome&logoColor=white)](https://fontawesome.com)
<br>
[![Live on GitHub Pages](https://img.shields.io/badge/Live_on-GitHub_Pages-222222?logo=githubpages&logoColor=white)](https://eslamraafat1.github.io/Party/)

**[Live demo](https://eslamraafat1.github.io/Party/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Party landing page hero and singers accordion on desktop" width="100%">

</div>

<table>
  <tr>
    <td width="40%"><img src="docs/screenshots/mobile.jpg" alt="Party landing page on an iPhone 13 viewport"></td>
    <td width="60%">
      <b>Sections</b><br>
      Hero with an "open" menu button · Singers accordion · Countdown (days / hours / minutes / seconds) · Join us / contact info with a message form and social links.
    </td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>Desktop 1440 × 900 above</sub></td>
  </tr>
</table>

---

## Overview

A **learning project** from my 2022 front-end course. The brief was a single event page whose interactions are written in jQuery. The copy is placeholder text (lorem ipsum, sample address and email).

What I practised:

- DOM traversal and animation in jQuery (`.animate()`, `.slideToggle()`, `.next()`, `.not()`)
- Timers with `setTimeout` and `Date` arithmetic
- Reacting to input events to give live feedback

## Features

- **Off-canvas side menu** (Home, Details, Duration, Contact) that slides in from the left with `.animate()` and closes with the × button.
- **Singers accordion:** clicking a singer's name opens their text and closes the others. The first one starts open.
- **Countdown timer** to a fixed event date, updated every second.
- **Message box character counter:** counts down from 100 as you type and shows a message when you run out.
- Contact info block with Font Awesome icons and social links.

### Known limitations

- The countdown's event date is hard-coded in `style.js` and has passed, so the timer now shows negative values.
- The page has no `<meta name="viewport">`, so phones render the desktop layout scaled down.
- The form has no submit handler (front-end only).

## Tech stack

| Layer | Tools |
| --- | --- |
| Markup and styles | HTML5, CSS3, Bootstrap 5.2 (local copy) |
| Scripting | jQuery 3.6.1, vanilla JavaScript |
| Icons | Font Awesome Free 6.1.2 (local copy) |
| Hosting | GitHub Pages |

## Project structure

```text
.
├── index.html            # the whole page
├── style.css             # layout and theme
├── style.js              # side menu, accordion, countdown, character counter
├── bootstrap.min.css · bootstrap.bundle.min.js · jquery-3.6.1.min.js
├── font/ · webfonts/     # Font Awesome
├── image/                # hero background
└── docs/screenshots/     # README images
```

## Getting started

No build step. Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/Eslamraafat1/Party.git
cd Party
npx serve .          # http://localhost:3000
```

## Deployment

Hosted on **GitHub Pages** from the `master` branch: **https://eslamraafat1.github.io/Party/**

## Author

**Eslam Raafat**, Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)
