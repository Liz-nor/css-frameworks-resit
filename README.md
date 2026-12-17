# Dishly

Dishly is a recipe website built with Bootstrap 5 and Sass for the Noroff CSS Frameworks resit. Users can browse recipes, read a full recipe, and manage their own recipes from a profile page.

![Dishly welcome page](img/Screenshot-welcomepage.png)

## Pages

| Page       | File          | Content                                                                                             |
| ---------- | ------------- | --------------------------------------------------------------------------------------------------- |
| Home       | `index.html`  | Hero section, search bar, sort dropdown (Newest / Oldest) and a grid of recipe cards                |
| Recipe     | `recipe.html` | A single recipe (Spicy Honey Glazed Salmon) with ingredients and instructions                       |
| My Profile | `admin.html`  | Profile card, a form for creating a new recipe, and the user's recipes with Edit and Delete buttons |

The site is a static front-end design. The search, sorting, forms and buttons are not connected to any JavaScript or backend yet.

## Built with

- [Bootstrap 5.3](https://getbootstrap.com/), customised through Sass variables
- [Sass](https://sass-lang.com/) for compiling the styles
- Google Fonts: Poppins (body text), Playfair Display (headings) and Birthstone (welcome heading)

## Design

Bootstrap's default theme colours are overridden in `styles/variables.scss`:

| Variable            | Colour                  | Use                         |
| ------------------- | ----------------------- | --------------------------- |
| `$primary`          | `#708238` (olive green) | Main buttons and accents    |
| `$secondary`        | `#c96a4a` (terracotta)  | Secondary buttons           |
| `$dark`             | `#3d2f25` (dark brown)  | Navbar and dark backgrounds |
| `$background-color` | `#f8f3ec` (cream)       | Page background             |

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/Liz-nor/css-frameworks-resit.git
   cd css-frameworks-resit
   ```

2. Install the dependencies:

   ```bash
   npm install
   ```

3. Compile the Sass:

   ```bash
   npm run build   # compile once
   npm run watch   # recompile on every save
   ```

4. Open `index.html` in a browser, or use an extension such as Live Server in VS Code.

## Author

Lise Ervik - Noroff Front-end Development
