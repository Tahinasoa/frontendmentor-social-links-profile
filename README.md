# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

My personal goal went beyond matching the design: I already know React and TypeScript, and I wanted to get better at making things look good, not only work. So I focused on **spacing, typography and accessible, semantic HTML**.

### Screenshot

| Desktop (1440x960) | Mobile (375x667) |
| --- | --- |
| ![Desktop screenshot](./screenshots/1440x960.png) | ![Mobile screenshot](./screenshots/375x667.png) |

| Hover state | Focus state |
| --- | --- |
| ![Hover state](./screenshots/1440x960_hover.png) | ![Focus state](./screenshots/1440x960_focus.png) |

**Lighthouse results** (measured with [PageSpeed Insights](https://pagespeed.web.dev/) on the deployed site):

| Performance | Accessibility | Best Practices | SEO |
| :---: | :---: | :---: | :---: |
| 96 | 100 | 100 | 91 |

### Links

- Solution URL: [github.com/Tahinasoa/frontendmentor-social-links-profile](https://github.com/Tahinasoa/frontendmentor-social-links-profile)
- Live Site URL: [tahinasoa.github.io/frontendmentor-social-links-profile](https://tahinasoa.github.io/frontendmentor-social-links-profile/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Fluid layout with `rem` units (no fixed card width)
- [Inter](https://fonts.google.com/specimen/Inter) (variable font) via Google Fonts
- Hosted on GitHub Pages

### What I learned

**Centering with flexbox and `margin: auto`.** This was my favorite discovery. With `body` as a flex column and `min-height: 100dvh`, a single `margin: auto` on `main` centers the card in both directions and pushes the footer area down, with no wrapper `<div>` needed. Using `min-height` instead of `height` means the content can still grow at high zoom levels.

```css
body {
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
}

main {
  width: min(85%, 24rem);
  margin: auto;
}
```

**Spacing is where "ugly" comes from.** My first version looked cramped compared to the design. Measuring it showed that almost everything was too tight (card padding, button height, gaps). Spacing is the area where my result still differs most from the design, so it is what I want to keep improving. What I took away:

- Use `rem` instead of `px` for sizes and spacing, so the page respects the user's font size.
- Stick to **multiples of 4** for spacing values. Constraining myself to a scale gives much more consistent results than picking numbers by feel.
- A button's height is `line-height + 2 × vertical padding`, so it can be calculated rather than guessed.
- Default margins (like the one on `<ul>`) can add up with `gap` in a flex container.

**Every semantic element must earn its place.** I started with `<article>`, `<address>` and `<nav>`, and tested each by asking what changes for the user if it's removed. I ended with a simple structure: one `<main>`, an `<h1>` with the name, and a plain `<ul>` of links. I also chose `alt=""` for the photo, because it is decorative and the name is already written right next to it.

**Image optimization made a real difference.** The original profile photo was a 400×400 PNG of more than 300 KB, displayed at 88px. I resized it and converted it to WebP, which brought it down to about 15 KB. I also learned that the `width` and `height` attributes on `<img>` take plain numbers (no `px`) and help the browser reserve space, which protects against layout shifts.

```html
<img class="photo" src="./assets/images/tahinasoa.webp" alt="" width="176" height="176">
```

```css
.photo {
  width: 88px;
  height: auto;
}
```

**Measure in the right conditions.** My first Lighthouse runs gave 57 to 65 for a tiny static page, which made no sense. The report showed that over 500 KiB of scripts came from my own browser extensions (React DevTools and a dark mode extension). Testing the deployed site with PageSpeed Insights gave 96. The lesson: make sure you are measuring your page, not your setup.

**Smaller decisions worth remembering:**

- I shortened the name to "R. Tahinasoa" in the `<h1>` because "Randrianarimanana" is long enough to break the layout on narrow screens.
- I kept the quotation marks around the description to match the design, even though they are decorative.
- Hover and keyboard focus share the same highlight, and focus adds a visible outline so keyboard users can always tell where they are.
- I used a variable font (a single file, all weights available) and checked in the Network tab that the cost was small.
- The W3C validator reports no errors on the final HTML.

### Continued development

- Keep working on **spacing**, since it's where my version still differs most from the design. I'd like to define a spacing scale as CSS custom properties (like I did for colors) and use it everywhere.
- Choose spacing values more consistently from the very start of a project instead of adjusting them at the end.
- Look into the SEO audit (91), starting with the page metadata.
- Keep going with the Frontend Mentor challenge roadmap, since it already provides a progression of difficulty.


### AI Collaboration

I used **Claude** as an explainer and reviewer, not as a code generator. **I wrote all the HTML and CSS myself, and no line of code in this project was generated by AI.**

- **How I used it:** explaining documentation and best practices, reviewing my HTML semantics, discussing options (for example centering strategies, `rem` conversion, font weights) and interpreting tool output such as the W3C validator and Lighthouse reports.
- **What worked well:** instead of handing me solutions, it asked questions and pointed out problems for me to fix, which meant I understood each decision. It also helped me notice things like hidden default margins and the extension-skewed Lighthouse scores.
- **What didn't:** some measurements and size estimates it suggested were approximations, so I still had to compare my page to the design and choose the final values myself. It also made a wrong guess about web fonts being the main cause of my slow Lighthouse score, which I disproved by testing.
- **README:** I wrote this README together with Claude, using my answers to its questions.

## Author

- Website - [github.com/Tahinasoa](https://github.com/Tahinasoa)
- Frontend Mentor - [@Tahinasoa](https://www.frontendmentor.io/profile/Tahinasoa)
- LinkedIn - [Tahinasoa Randrianarimanana](https://www.linkedin.com/in/tahinasoa-randrianarimanana-95aa07282/)
