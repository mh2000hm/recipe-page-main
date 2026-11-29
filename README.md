# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

## Overview

### Screenshot

![](./Screenshot0.jpeg)

### Links

- Solution URL: [Solution URL](https://github.com/mh2000hm/recipe-page-main)
- Live Site URL: [Live Site URL](https://mh2000hm.github.io/recipe-page-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Figma

### What I learned

I learned how to use CSS media queries to create responsive layouts:
```css
@media screen and (max-width: 800px) {
  main {
    max-width: 100vw;
    padding: 0;
  }
}
```

I learned to use root em (rem) unit for padding and margins:
```css
.recipe-intro {
  margin-bottom: 1.75rem;
}
```

I learned to use the marker pseudo element to style bullets and numbers in lists:
```css
.preparation-time-card ul li::marker {
  color: var(--Rose-800);
}
```

I learned how to select the last child belonging to a specific type:
```css
table tbody tr:nth-last-of-type(1) {
  border-bottom: none;
}
```

### Continued development

I want to get more proficient with relative units. I also want to get more practice with CSS media queries.

### Useful resources

- [W3 CSS Media Queries](https://www.w3schools.com/css/css3_mediaqueries.asp) - This helped me learn how to apply media queries
- [Mozilla MDN <li> HTML list item element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/li) - This reference helped me understand how to create ordered and unordered lists in HTML
