# CalcPal – Project Architecture


## CalcPal Screenshots

### Graphing Calculator
![CalcPal Graphing Calculator](graphing-calculator-1.png)

### Graphing Calculator with x² Function
![CalcPal Graphing Calculator with x²](graphing-calculator-2.png)

### Basic Calculator
![CalcPal Basic Calculator](calcpal-basic-calculator.png)


## 1. Overview

CalcPal is a static, client-side web application. The browser loads the HTML pages, applies CSS for presentation, and runs JavaScript for calculator behavior and graph rendering. There is no server-side application, API layer, or database in the supplied project.

## 2. High-level structure

```text
                        Browser
                           |
             +-------------+-------------+
             |                           |
       index.html                  Graphing.html
     Basic calculator             Graphing calculator
             |                           |
      +------+------+              +-----+------+
      |             |              |            |
  style.css     script.js       graph.css    graph.js
      |             |              |            |
      |       Calculator state     |       Function list,
      |       and operations       |       ranges and canvas
      |                            |            |
      +-------------+--------------+------------+
                    |
               images/ assets
```

The informational pages (`about.html`, `contact.html`, and `terms.html`) use the site's shared visual styling and navigation. Image assets are stored in `images/`.

## 3. Main files and responsibilities

| File | Responsibility |
|---|---|
| `index.html` | Defines the basic calculator interface and site navigation. |
| `script.js` | Handles calculator input, operations, display updates, theme selection, and responsive navigation. |
| `style.css` | Styles the main site and basic calculator. |
| `Graphing.html` | Defines the graph canvas, graph settings, function input, presets, and function table. |
| `graph.js` | Stores plotted functions, converts mathematical expressions, draws axes/grid, and plots curves on the canvas. |
| `graph.css` | Styles the graphing calculator page. |
| `about.html` | About page content. |
| `contact.html` | Contact page content. |
| `terms.html` | Terms and conditions content. |
| `background.js` | Additional background-related JavaScript asset. |
| `images/` | Logo, favicon, touch icon, and social icons. |

## 4. Basic calculator flow

1. `index.html` provides buttons and the input/output display elements.
2. `script.js` waits for `DOMContentLoaded`, then selects the required elements.
3. Calculator state is maintained in JavaScript variables: `currentInput`, `previousValue`, `operator`, `awaitingNewOperand`, and `isCalculated`.
4. Button interactions update the current input or select an operation.
5. When an operation is completed, the calculation logic applies the selected operator and refreshes the display.
6. `AC` resets calculator state; `DEL` removes the last entered character.

Supported binary operations are addition (`+`), subtraction (`-`), multiplication (`×`), division (`÷`), and power (`^`). Factorial is handled as a single-value operation. Division by zero and unsupported numeric results are handled by the calculator's error/display logic.

## 5. Graphing flow

1. `Graphing.html` creates the `<canvas id="graph">` element and controls for ranges, step size, degree mode, function input, and color.
2. `graph.js` obtains the canvas 2D rendering context and initializes the default X/Y ranges to -10 through 10.
3. When a function is added, its expression and selected color are stored in an in-memory `functions` array.
4. The graph is redrawn: the canvas is cleared, the grid and axes are rendered, and each stored function is plotted.
5. Range controls update the graph boundaries. The resize handler adjusts the canvas to its container and redraws it.
6. Preset buttons populate the expression field. The function table's Remove action deletes the corresponding function and redraws the graph.

The graph supports common mathematical functions including sine, cosine, tangent, exponential, logarithm, square root, and absolute value, as well as powers. The degree-mode control changes trigonometric input handling.

## 6. State and persistence

- Basic calculator state exists in JavaScript memory while the page is open.
- The selected light/dark theme is persisted in browser `localStorage` under the `theme` key.
- Graph functions and graph range settings are held in page memory; the supplied implementation does not persist them across reloads.
- There is no user account, backend storage, or database integration in the supplied source.

## 7. Runtime dependencies

The project uses browser-native technologies: HTML, CSS, JavaScript, the Canvas 2D API, and `localStorage`. No external JavaScript framework, package installation, compilation, or build process is required by the supplied files.

## 8. Important implementation consideration

The graphing implementation converts user-entered expressions into JavaScript expressions for plotting. This is convenient for a small demonstration, but it is not a safe substitute for a dedicated mathematical expression parser when accepting untrusted input. A production version should validate and parse expressions with a restricted grammar before evaluation.
