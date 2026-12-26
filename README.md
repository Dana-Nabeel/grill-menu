# Grill BBQ Menu

An interactive restaurant menu in English and Arabic. Visitors can browse and search the menu, customize an item and build an order. Built with plain JavaScript, with the menu loaded from a REST API.

**[Live demo](https://dana-nabeel.github.io/grill-menu/)**

![Menu page](docs/screenshots/home.jpg)

## Features

- **Live menu:** categories, items, prices and discounts come from an API. If it can't be reached, a local copy of the menu is used instead.
- **Search and category tabs** to find an item quickly.
- **Customize an item:** size, extras, things to remove, quantity and notes.
- **Cart** with a running total, kept in the browser between visits.
- **English and Arabic**, including right-to-left layout. The chosen language is remembered.
- **Sign-up and login forms** with validation and clear error messages in both languages.
- **Responsive** from small phones to desktop.

| Customize an item | Arabic, right to left |
|---|---|
| ![Customize window](docs/screenshots/customize.jpg) | ![Menu in Arabic](docs/screenshots/arabic.jpg) |

## Built with

- HTML5 and CSS3
- [Bootstrap 5](https://getbootstrap.com)
- JavaScript, with no framework
- [SweetAlert2](https://sweetalert2.github.io) for pop-up messages

## Run it locally

Clone the repository, then open `index.html` in a browser, or serve the folder:

```bash
npx serve
```

## Project structure

```
index.html      Menu page
contact.html    Login and sign-up page
css/style.css   Project styles
js/script.js    Menu, cart, language and forms
images/         Logo and food photos
docs/           Screenshots for this README
```

## Notes

- This is a front-end demo for a fictional restaurant. Placing an order, signing up and logging in only show a message: nothing is sent and no account is created.
- Hero photo: [rawpixel](https://www.rawpixel.com/image/5924965/photo-image-public-domain-green-food), CC0.
- First built in January 2026 as part of a JavaScript course, then improved in December 2026.

---

© 2026 Developer Dana Nabeel Salem
