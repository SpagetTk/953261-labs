# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Pongphat Sermpanich |
| **Nickname** | Tonkla |
| **Student ID** | 692115029 |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

I learned that `fetch` is asynchronous: the first `await` gets the response, and another `await` is needed to read its JSON body. While the menu loads, the page shows a loading message; if the request fails, it shows an error message instead.

## AI-use statement

I used the Copilot AI assistant to explain asynchronous JavaScript and help debug and implement parts of the menu and weather features.
