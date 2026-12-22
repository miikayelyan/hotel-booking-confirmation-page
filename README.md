# Frontend Mentor - Hotel booking confirmation page solution

This is a solution to the [Hotel booking confirmation page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/hotel-booking-confirmation-page).

## Table of contents

- [Overview](#overview)
- [My process](#my-process)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page
- Open and close the navigation menu on smaller screens
- Copy the Wi-Fi password using the copy button (optional, not implemented yet)

### Screenshot

![Screenshot of the booking confirmation page](./screenshot.jpg)

### Links

- Solution URL: [GitHub repository](https://github.com/miikayelyan/hotel-booking-confirmation-page.git)
- Live Site URL: [View the site](https://miikayelyan.github.io/hotel-booking-confirmation-page/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Media queries (desktop-first)
- HTML Popover API for the mobile menu

### What I learned

The Popover API can open and close a mobile menu without any JavaScript:

```html
<button type="button" aria-label="Open menu" popovertarget="sidebar">
  ...
</button>
<aside id="sidebar" popover>...</aside>
```

I also learned that GitHub Pages project sites need relative image paths (`./assets/...`), otherwise the images return 404.

### Continued development

- Make the copy button work with JavaScript
- Add hover and focus states to every button

### AI Collaboration

I used Claude to write the responsive CSS, debug image paths on GitHub Pages, and draft this README.

## Author

- GitHub - [@miikayelyan](https://github.com/miikayelyan)
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/miikayelyan)
