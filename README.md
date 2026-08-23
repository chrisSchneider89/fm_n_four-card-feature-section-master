# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](../fm_n_four-card-feature-section-master/screenshots/desktop.png)
![](../fm_n_four-card-feature-section-master/screenshots/mobile.png)

### Links

- Solution URL: [https://chrisschneider89.github.io/fm_n_four-card-feature-section-master/]

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox

**Note: These are just examples. Delete this note and replace the list above with your own choices**

### What I learned

I implemented this project using HTML and CSS. I worked exclusively with Flexbox. I'm very satisfied with how the mockup turned out,
because the images are aligned at the same height where the other containers begin.
I achieved this using the CSS code shown below.

To see how you can add code snippets, see below:

```css
picture {
  display: flex;
  justify-content: flex-end;
  height: 60px;
  margin: 30px 0px 0 30px;
}

.card {
  width: 380px;
  height: 280px;
  margin: 0 30px 30px 30px;
  border-radius: 8px;
  padding: 30px 47px 47px 34px;
  -webkit-box-shadow: 0px 15px 25px -7px rgba(0, 0, 0, 0.5);
  box-shadow: 0px 15px 25px -7px rgba(0, 0, 0, 0.5);

  p {
    font-size: 13px;
    line-height: 160%;
    letter-spacing: 0px;
    color: var(--color-paragraph);
  }
}
```

### Continued development

I want to get better at creating responsive designs for mobile devices. I still face some challenges, especially when it comes to typography.
