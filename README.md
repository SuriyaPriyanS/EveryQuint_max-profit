# Max Profit Solver

A lightweight browser-based scheduler and optimizer for the `Mars Land Max Profit` problem.

## Project Overview

This project calculates the optimal combination of developments within a fixed total time limit to maximize earnings. It includes:

- `index.html` — interactive UI and visualization
- `style.css` — modern glassmorphism layout and timeline styling
- `app.js` — solver logic, UI rendering, and playground interaction
- `test.js` — command-line validation script for algorithm behavior

## Features

- Solve maximum profit for given time units `n`
- Show all optimal solutions for Theatre, Pub, and Commercial Park builds
- Visual timeline rendering of selected solution
- Interactive manual build playground for trial-and-error scheduling
- Built-in algorithm test cases for validation

## Usage

1. Open `index.html` in a browser.
2. Enter the total time limit in the input field.
3. Click `Solve` to compute the maximum earnings and valid build combinations.
4. Select a solution to see the construction timeline.
5. Use the manual playground buttons to compare your own build schedule.

## Run Tests

If you have Node.js installed, run:

```bash
node test.js
```

Expected output shows whether the sample profit cases passed.

## Notes

- The solver uses integer-based time units and computes earnings based on project completion order.
- `test.js` validates the core algorithm with predefined cases and exits with status code `0` on success.
