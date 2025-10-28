# Frontend Mentor - Article preview component solution

This is a solution to the [Article preview component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/article-preview-component-dYBN_pYFT). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the component depending on their device's screen size
- See the social media share links when they click the share icon

### Screenshot

![](![alt text](image.png))

### Links

- Solution URL: (https://github.com/korcakSEA/article-preview-component-master.git)
- Live Site URL: (https://korcaksea.github.io/article-preview-component-master/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties, SCSS
- Flexbox
- Mobile-first workflow
- JavaScript

### What I learned

In this project my major learnings is coding the popover menu.

you can check the code snippets, see below:

```css
 // Social Icons
  .share-menu {
    position: absolute;
    bottom: 0;
    width: 100%;
    height: px-to-rem(76);
    padding: px-to-rem(16) px-to-rem(32);
    background-color: $clr-grey-900;
    border-bottom-left-radius: 10px;
    border-bottom-right-radius: 10px;
    display: none;
    align-items: center;

    @include respond-to(tablet) {
      width: max-content;
      height: fit-content;
      padding: px-to-rem(18) px-to-rem(38);
      bottom: 94px;
      right: -68px;
      border-radius: 10px;
    }

    @include respond-to(desktop) {
      bottom: 84px;
      right: -62px;
    }

    .content {
      display: flex;
      align-items: center;
      gap: px-to-rem(24);

      p {
        text-transform: uppercase;
        @include text-preset-3();
        color: $clr-grey-400;
      }

      .social-icons {
        display: flex;
        align-items: center;
        gap: px-to-rem(16);

        a {
          height: px-to-rem(20);
        }
      }
    }

    &.active {
      display: flex;
    }

    &::after {
      content: '';
      position: absolute;
      bottom: -12px; // move it below the bar
      left: 50%; // center horizontally
      transform: translateX(-50%);

      width: 0;
      height: 0;

      border-left: px-to-rem(12) solid transparent;
      border-right: px-to-rem(12) solid transparent;
      border-top: px-to-rem(12) solid $clr-grey-900;
    }
  }
}
```

## Author

- Website - (https://korcaksea.github.io/myPortfolio/)
- Frontend Mentor - [@korcakSEA](https://www.frontendmentor.io/profile/korcakSEA)

