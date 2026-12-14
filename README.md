# Advanced Calculator

A dependency-free calculator with a glassmorphism interface, scientific functions, live previews, persistent history, and a photo backdrop that changes to a random image every 10 seconds.

![Advanced Calculator running over a rotating photo background](calculator-screenshot.png)

## Highlights

- **Basic and scientific modes** with dedicated keypads and a `2nd` function layer.
- **Live result preview** while you type, plus clear error messages for invalid input.
- **Full expression parser** with correct operator precedence, parentheses, implicit multiplication, powers, factorials, percentages, and a set of scientific functions.
- **Calculation history** — the last 50 calculations are saved in `localStorage`; click any entry to reuse its result.
- **Memory keys** — `MC`, `MR`, `M+`, `M-`, and `MS`.
- **Keyboard support** for numbers, operators, evaluation, editing, and constants.
- **Rotating photo background** — picks one of the 54 images in `assets/` at random every 10 seconds, avoids immediate repeats, preloads the next image, and crossfades between them. Motion is disabled when the visitor prefers reduced motion.
- **Responsive glass design** with a solid-panel fallback for browsers without `backdrop-filter`.
- **Zero dependencies** — one HTML file and a folder of images. No build step.

## Run locally

No installation or build process is required.

```bash
git clone https://github.com/oseifelix/Calculator.git
cd Calculator
```

Open `calculator.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000/calculator.html>.

Serving over HTTP is recommended because some browsers restrict `localStorage` on `file://` pages.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. Open <https://oseifelix.github.io/Calculator/calculator.html>.

## Controls

### Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `0`–`9`, `.` | Enter a number |
| `+`, `-`, `*`, `/`, `%`, `^`, `!`, `(`, `)` | Enter an operator or grouping |
| `Enter` or `=` | Evaluate the expression |
| `Backspace` | Delete the last token |
| `Esc` or `Delete` | Clear the current expression |
| `P` | Insert π |
| `E` | Insert Euler's number |

### Scientific functions

These function names can be typed directly into the display:

```text
sin  cos  tan  asin  acos  atan
sinh  cosh  tanh
ln  log  sqrt  cbrt  abs  exp
round  floor  ceil
```

Constants and special values:

```text
pi  e  tau  ans  rand
```

Additional syntax:

```text
2(3 + 4)     implicit multiplication
2^8          power
5!           factorial (non-integers supported via gamma)
50%          postfix percent (divides by 100)
sqrt(2)      parentheses or sin30 style also work
```

Trigonometric functions use degrees, and inverse trigonometric functions return degrees.

### Scientific keypad

- `x²`, `x³`, `xʸ`, `√`, `∛`, `n!`, `1/x`, and `|x|` are available as dedicated keys.
- Press `2nd` to switch the next press of `sin`, `cos`, `tan`, `ln`, or `log` to `sinh`, `cosh`, `tanh`, `eˣ`, or `10ˣ`. The layer resets after one key.
- The `DEG` flag in the display confirms degree mode.

### Memory and history

- `MS` stores the last evaluated result in memory.
- `M+` and `M-` add or subtract the last result from memory.
- `MR` inserts the stored memory value.
- `MC` clears memory; an `M` flag appears while memory is non-zero.
- Use the **History** toggle to show the last 50 calculations.
- Click a history item to place its result back into the expression.

## Customizing the background rotation

The filename list and interval live near the top of the inline script in `calculator.html`:

```js
const BACKGROUNDS = [
  "ocean.jpg",
  // ...the other images in assets/
];
const BACKGROUND_INTERVAL = 10000; // milliseconds
```

To add a new image:

1. Copy it into `assets/`.
2. Add its filename to the `BACKGROUNDS` array.
3. Optionally adjust `BACKGROUND_INTERVAL`.

Filenames are URL-encoded at runtime, so names with spaces and parentheses work automatically. The next random image is preloaded before it is shown, reducing the chance of a visible delay.

The crossfade is defined by the `.bg-img` transition in the stylesheet. To disable the fade, set its `transition` to `none`.

## Project structure

```text
Calculator/
├── calculator.html   # Markup, styles, calculator logic, background rotation
├── assets/           # 54 background images
├── calculator-screenshot.png  # Preview used in this README
├── LICENSE           # MIT license
└── README.md
```

## Implementation notes

- The calculator uses a custom recursive-descent parser rather than `eval()`, so only supported functions and operators are accepted.
- Results are rounded to 12 significant digits to suppress floating-point noise, and large or very small values are shown in exponential notation.
- History is stored under the `calc-history` key in `localStorage`.
- `window.calc` exposes the calculator state, parser, and formatter for debugging in the browser console.

## Browser support

The app works in current versions of Chrome, Edge, Firefox, and Safari. Browsers without `backdrop-filter` support fall back to opaque panels so the interface remains readable.

## Image credits

- `yu-hosoi-qplKfNIP_5g-unsplash.jpg` — Yu Hosoi on Unsplash
- `pexels-karolina-grabowska-4207905.jpg`, `pexels-karolina-grabowska-4207909.jpg` — Karolina Grabowska on Pexels
- `pexels-pixabay-264537.jpg` — Pixabay on Pexels
- The remaining images are AI-generated or other assets supplied for this project.

## License

Released under the MIT License. See [LICENSE](LICENSE) for details.
