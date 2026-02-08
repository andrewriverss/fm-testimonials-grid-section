# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - Testimonials grid section solution](#frontend-mentor---testimonials-grid-section-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Useful resources](#useful-resources)
  - [Author](#author)

## Overview

### Screenshot

![](./screenshot.png)

### Links

- Solution URL: [here](https://www.frontendmentor.io/solutions/testimonials-grid-section-w-bem-scss-grid-VVV4R-lZp3)
- Live Site URL: [here](https://andrewriverss.github.io/fm-testimonials-grid-section/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- BEM
- Sass
- Mobile-first workflow

### What I learned

For this project I've learn to use CSS Grid to place elements in specific parts of the webpage based on the grid areas of the grid container.

```css
.testimonials {
  width: min(100%, 69.6875rem);
  display: grid;
  grid-template-columns: 1fr;
  grid-template-areas:
    "one"
    "two"
    "three"
    "four"
    "five";
  gap: 2.125rem;

  @media (min-width: 768px) {
    grid-template-columns: repeat(4, 1fr);
    grid-template-areas:
      "one one two five"
      "three four four five";
    gap: 1.375rem 2rem;
  }
}
```

### Continued development

I will continue to explore how to make responsive designs using CSS Grid.

### Useful resources

- [Learn CSS Grid the easy way](https://www.youtube.com/watch?v=rg7Fvvl3taU) - This helped me to understand the various ways to use CSS Grid.

## Author

- Website - [Andres Rios](https://andrewriverss.github.io/portfolio/)
- Frontend Mentor - [@andrewriverss](https://www.frontendmentor.io/profile/andrewriverss)
