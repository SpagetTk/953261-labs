# 953261 Lab 4 — Kad Café Server

A Node.js and Express 5 API and order page for Kad Café.

| Student information | |
|---|---|
| **Name** | Pongphat Sermpanich |
| **Nickname** | Tonkla |
| **Student ID** | 692115029 |
| **Section** | 701 |

## Requirements

- Node.js 22 or later
- npm

## Install and run

From this project folder, install the dependencies and start the server:

```bash
npm install
npm start
```

Open the order page at [http://localhost:3000](http://localhost:3000). The API testing page is at [http://localhost:3000/try.html](http://localhost:3000/try.html). Stop the server with `Ctrl+C`.

Other useful commands:

```bash
npm test         # Run the automated tests
npm run warmup   # Run the Part B warm-up exercise
```

## API

All API responses use JSON unless noted otherwise.

| Method and path | Description | Successful response |
|---|---|---|
| `GET /api/hello` | Welcome message | `200` with `{ "message": "Sawasdee from Kad Café" }` |
| `GET /api/shop` | Get café information | `200` with the shop object |
| `GET /api/menu` | Get all menu items | `200` with an array of menu items |
| `GET /api/menu?category=drink` | Filter menu items by category | `200` with a filtered array |
| `GET /api/menu/:id` | Get one menu item, for example `/api/menu/F01` | `200` with the item; `404` if it does not exist |
| `POST /api/orders` | Create an order | `201` with the saved order |
| `GET /api/orders` | List current orders | `200` with an array of orders |
| `DELETE /api/orders/:id` | Cancel an order by its ID | `204` with no body; `404` if the ID does not exist |

Create an order by sending a JSON body like:

```json
{
  "itemId": "D01",
  "qty": 2
}
```

The item ID must exist, and `qty` must be a positive whole number. Invalid orders return `400` with an error message.

After an order is canceled, the remaining order IDs are renumbered consecutively, and the next order gets the next available number. Orders are stored in memory, so they are cleared when the server restarts.

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned

`400 Bad Request` means the request was sent to a valid endpoint but its data is invalid, such as an unknown menu item or an invalid quantity. `404 Not Found` means the requested resource or route does not exist. Orders are kept in memory rather than a database, so they do not persist after restarting the server.

## AI-use statement

GitHub Copilot, an AI assistant, helped me understand and update the order-cancellation behavior and write this README. I reviewed the changes and ran `npm test`.
