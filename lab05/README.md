# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | Pongphat Sermpanich |
| **Nickname** | Tonkla |
| **Student ID** | 692115029 |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| `/menu` | `menu.ejs` | `title`, `items` |
| `/menu/:id` | `item.ejs` | `title`, `item` |
| `/about` | `about.ejs` | `title`, `shop` |
| unknown address | `404.ejs` | `title` |

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

`<% %>` runs JavaScript but does not print output, while `<%= %>` safely prints a value into the HTML. `<%- %>` prints output without escaping and is used in this lab to include partial templates. Partials let repeated header, footer, and head markup live in one place and be reused across every page.

## AI-use statement

Used GitHub Copilot to explain errors and help implement the Express routes and EJS templates.
