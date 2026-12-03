# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

### Screenshot

![Screenshot of my blog preview card solution](./assets/images/image.png)

### Links

- Solution URL: [GitHub repository](https://github.com/mariamtamer986/blog-preview-card)
- Live Site URL: [Live site URL](https://mariamtamer986.github.io/blog-preview-card/)

## My process

### Built with

- HTML5 markup
- CSS
- Flexbox
- [Google Fonts](https://fonts.google.com/specimen/Figtree) - Figtree

### What I learned

This was one of my first projects, and I learned a lot about how CSS layout actually works.

**IDs vs. classes**

I started out styling elements with IDs, then switched to classes. IDs are meant for things that are unique on the page, while classes can be reused (for example, if the page had more than one card). IDs are also much more "specific" in CSS, which makes them harder to override later.

**Web fonts only include the weights you load**

My `font-weight` wasn't changing no matter what value I used. The reason was that the font I was using had only one weight loaded from Google Fonts. Once I switched to Figtree, which was loaded with a full range of weights, `font-weight` worked.

**Aligning one flex item differently with `align-self`**

I wanted only the illustration centered while everything else stayed left-aligned. Instead of nesting more flexboxes, I used `align-self` on just that one item:

```css
.card {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
}

.card .illustration {
    align-self: center;
}
```

**Grouping elements and using `gap`**

Instead of using `float` for the avatar and name, I wrapped them in their own `.profile` container, made it a flexbox, and used `gap` for the space between them instead of padding.

**Fixed sizes vs. percentages**

I first used percentages everywhere to be responsive, but `width: 20%` made the card tiny on a phone. Using `max-width` lets the card shrink on small screens but stop growing on big ones. Small things like the avatar work better with a fixed size, and text containers like the "Learning" tag work best with no width at all, sized by their content and padding.

**Centering the card while keeping the footer on screen**

There were two separate problems here:

1. The browser adds a default `margin` to `body`, so `height: 100vh` plus that margin was taller than the screen and caused a scrollbar.
2. An `auto` margin takes all the leftover space. When I put `margin-top: auto` on the footer, it pushed the card to the top. Putting `auto` margins on the card's top and bottom instead keeps the card centered and pushes the footer down.

```css
body {
    margin: 0px;
}

.card {
    margin-top: auto;
    margin-bottom: auto;
}
```

**Hover and focus need a real interactive element**

At first I added `:hover` and `:focus` to the `<h1>`. Hover worked, but pressing Tab never reached the heading, because headings aren't interactive. I put a link inside the heading so it's actually clickable and keyboard users can reach it:

```html
<h1><a href="https://github.com/mariamtamer986">HTML & CSS foundations</a></h1>
```

**Block vs. inline elements**

After adding the link, my heading margins stopped working. `<a>` is an inline element, and browsers ignore top and bottom margins on inline elements. I split the styles: spacing goes on the `h1` (the block box), and color and underline go on the `a`.

### Continued development

Things I want to keep practicing in future projects:

- Using semantic HTML correctly. Some of the text in my card (the tag, the date and the author name) uses `<h4>`, but it isn't really a heading. I want to get better at choosing the right element.
- Using `min-height` instead of `height` so layouts still work on very short screens.
- Using relative units like `rem` for font sizes.
- Getting spacing to match the design more closely, for example equal padding on all sides of the card and a round avatar.

### Useful resources

- [CSS-Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - A visual guide to flexbox, including the properties for individual flex items like `align-self`.
- [MDN: align-self](https://developer.mozilla.org/en-US/docs/Web/CSS/align-self) - How to align a single flex item differently from the rest.
- [MDN: :focus](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus) - How focus styles work for keyboard users.

### AI Collaboration

I used Claude Code as a mentor during this project. I set it up with Frontend Mentor's AGENTS.md instructions, so it gave hints, explanations and questions instead of writing the code for me. I wrote all the HTML and CSS myself.

- **How I used it:** asking "why" questions when something didn't work (like `font-weight` not changing or the page scrolling), and asking which approach was better (IDs vs. classes, float vs. flexbox, fixed sizes vs. percentages).
- **What worked well:** the hints made me figure out the fixes myself, so I understand why each one works. Testing focus with the Tab key showed me my heading wasn't actually reachable.
- **What I'd do differently:** inspect elements in the browser DevTools earlier, since that would have shown me things like the default body margin right away.

## Author

- GitHub - [Mariam Tamer](https://github.com/mariamtamer986)
- Frontend Mentor - [@mariamtamer986](https://www.frontendmentor.io/profile/mariamtamer986)
