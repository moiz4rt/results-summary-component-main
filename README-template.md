# Frontend Mentor - Results summary component solution

This is my solution to the [Results summary component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/results-summary-component-CE_K6s0maV).

## Table of contents

- [Overview](#overview)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### Links

- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

In this project I've used a lot of variables to understand the workflow of using them when testing responsiveness and resizing the layout from mobile to desktop .
When you use only hard coded values you can make the changes in the right spot, and the amount is not related to nothing. But when comes to make a real project you have to use a scale, and a change in one place can affect another.
So I just tried to use variables to everything and managed to organize my code.
The problems I ran into using variables came not because their use, but from using split media queries across the document to make the CSS more scoped.
Some elements on different scopes used the same values when desktop and different when mobile. So changing one value in one place can be very annoying.

### Continued development

I'm going to refine the use of variables to become even more scalable and easy to refactor.
Also I going to cultivate the habit of looking for patterns that both desktop and mobile version have in common, so I don't mess variables and their names up every time.
I love splitting CSS in scopes for readability, but maybe I still need to think better wether to split or not my media queries declarations throughout the document.

## Author

- Frontend Mentor - [@Moisés Cristiano Dutra Pastorio](https://www.frontendmentor.io/profile/moiz4rt)