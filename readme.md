# CalcPal – Online Calculator


## CalcPal Screenshots

### Graphing Calculator
![CalcPal Graphing Calculator](graphing-calculator-1.png)

### Graphing Calculator with x² Function
![CalcPal Graphing Calculator with x²](graphing-calculator-2.png)

### Basic Calculator
![CalcPal Basic Calculator](calcpal-basic-calculator.png)


CalcPal is a browser-based calculator built with HTML, CSS, and vanilla JavaScript. It provides a basic arithmetic calculator and a graphing calculator for plotting mathematical functions.

## Features

### Basic calculator
- Addition, subtraction, multiplication, and division
- Exponentiation (power) and factorial
- Decimal input, clear-all (`AC`), delete-last-character (`DEL`), and equals
- Input and result displays
- Light and dark themes, with the selected theme saved in browser `localStorage`
- Responsive navigation with a hamburger menu

### Graphing calculator
- Plot multiple functions on an HTML canvas
- Choose a separate color for each function
- Add preset functions: `sin(x)`, `cos(x)`, `tan(x)`, `exp(x)`, `log(x)`, `x^2`, `x^3`, `sqrt(x)`, `1/x`, and `abs(x)`
- Configure the visible X/Y ranges and sampling step
- Optional degree mode for trigonometric functions
- Remove plotted functions from the function list

### Informational pages
- About Us
- Contact Us
- Terms & Conditions

## Technologies

- HTML5
- CSS3
- JavaScript (vanilla)
- HTML Canvas API
- Browser `localStorage`

No package manager or build step is required. The project does not include a backend or database.

## Project structure

```text
calculator-main/
├── index.html          # Basic calculator page
├── script.js           # Basic calculator and shared UI behavior
├── style.css           # Main site and calculator styles
├── Graphing.html       # Graphing calculator page
├── graph.js            # Function plotting and graph controls
├── graph.css           # Graphing calculator styles
├── about.html          # About page
├── contact.html        # Contact page
├── terms.html          # Terms and conditions page
├── background.js       # Background-related script
└── images/             # Logo, icons, and favicon assets
```

## Run locally

1. Download or clone this repository.
2. Open the `calculator-main` folder.
3. Open `index.html` in a modern web browser.
4. Select **Math Tools → Graphing Calculator** to use the graphing page.

For a local development server, you can use the VS Code **Live Server** extension and choose **Open with Live Server** on `index.html`.

## Using the graphing calculator

1. Open `Graphing.html` from the navigation menu.
2. Enter a function using `x` (for example, `x^2` or `sin(x)`).
3. Select a plot color and choose **Add Function**.
4. Change the X/Y minimum and maximum values or the step size, then choose **Update Graph**.
5. Use the preset buttons to fill the function input, and use **Remove** in the function list to delete a plot.

## Notes

- The app runs in the browser; calculations and graph drawing are performed client-side.
- The graphing page evaluates entered mathematical expressions in JavaScript. Only enter expressions you understand and trust. This implementation is intended as a learning/demo project, not a hardened expression parser.
- The calculator uses JavaScript numbers, so floating-point precision limitations apply.

## Author

**Prashant Kumar**

-   LinkedIn: [Prashant
    Kumar](https://www.linkedin.com/in/prashant-kumar-97873624a/)
-   GitHub: [Devprk](https://github.com/Devprk)
- Live Link:https://calculator-z8o2.onrender.com
