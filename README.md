# JavaScript mini projects

Fifteen small projects in plain JavaScript, with no framework. I made them between June and
December 2025 to learn the basics properly.

| Project | What it does | What it practises |
| --- | --- | --- |
| `01_todo` | A to-do list that remembers your tasks | `localStorage` |
| `02_weather_api` | Shows the weather for a city | Fetching from an API |
| `03_ecommerce` | A small shop with a cart and a total | Events, updating the page |
| `04_expense_tracker` | Adds up your expenses | Forms, `localStorage` |
| `05_quiz` | A multiple-choice quiz with a score | State without a framework |
| `06_todo` | A to-do list for the terminal | Node.js, reading and writing files |
| `07_server` | A small web server | Node's `http` module |
| `08_quote_generator` | Shows a random quote you can tweet | `async`/`await` |
| `09_infinite-scroll` | Loads more photos as you scroll | Scroll events, the Unsplash API |
| `10_picture-in-picture` | Puts a shared screen in a floating window | Browser media APIs |
| `11_drag-and-drop` | A task board with four columns | Drag and drop |
| `12_math-sprint-game` | A timed maths game with best scores | Timers, game state |
| `13_animation` | A landing page that animates as you scroll | The AOS library |
| `14_form-validator` | A sign-up form that checks your answers | The browser's own form validation |
| `15_paint-clone` | A drawing app that can save your picture | Canvas |

## Run them

Most are web pages: open the project's `index.html` in a browser. Two run in Node.js.

The terminal to-do list can add and list tasks. Its `remove` command isn't finished.

```bash
cd 06_todo
node todo.js add "Buy milk"
node todo.js list
```

The web server runs at http://localhost:3001. From `06_todo`:

```bash
cd ../07_server
node server.js
```

`09_infinite-scroll` needs your own free Unsplash key, set as `apiKey` in `script.js`.
