# practice/

A small shopping cart. **Open `index.html` and you can see on screen exactly what is broken right now.**

> These files are kept in **English only**, so the Vietnamese and English tracks of the course
> both point at the same code. Nothing here needs translating.

## How to open it

**Open `index.html` in the browser built into Cursor.** Nothing else to install.

The page uses ES modules, so if you double-click the file and open it in your operating system's browser, **loading is blocked and the numbers stay as “…”** (a `file://` restriction).

**Without Cursor** (for example with the OpenCode app), run `node practice/serve.mjs` from the repo root and open `http://localhost:8080` in any browser. Keep that terminal open; stop it with `Ctrl+C`.

## Files

| File | What is in it | Good practice for |
|------|---------------|-------------------|
| `index.html` | The screen. It runs the three files below as they are | Leave it alone |
| `calculator.js` | Arithmetic plus `applyDiscount` (**not implemented**) | Implementing a function with Agent, explaining with Ask |
| `cart.js` | The cart. `getSubtotal` has a **bug that produces NaN** | `@` references, fixing a bug |
| `greeter.js` | The greeting shown in the page heading | Tab, `Ctrl+K` |
| `index.js` | Entry point for the terminal exercise | The combined exercise |
| `serve.mjs` | A tiny local server for `index.html` (`node practice/serve.mjs`) | Leave it alone |

## What you can see on screen

| On screen | State right now | File to fix |
|-----------|-----------------|-------------|
| 1. Apply a discount | **No discount happens** (the amount does not change) | `applyDiscount` in `calculator.js` |
| 2. Cart subtotal | Shows **NaN** | `getSubtotal` in `cart.js` |
| 3. Use a coupon | Shows **not implemented** | Add `applyCoupon` to `cart.js` |

Once you have fixed something and saved it, **reload the browser**. The display changes.

## Notes

**In Cursor, you do not need Node.js to run the page (`index.html`).** The built-in browser is enough. Without Cursor, Node.js runs `serve.mjs`.

Node.js is only needed for the terminal exercise that runs `index.js` (`node practice/index.js`). That file is ESM, which is why the `package.json` at the repo root has `"type": "module"`.
