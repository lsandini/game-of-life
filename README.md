# Conway's Game of Life

A minimal, single-file implementation of Conway's Game of Life using [p5.js](https://p5js.org/).

Based on [Daniel Shiffman's implementation](https://editor.p5js.org/codingtrain/sketches/UtSMCB1zv).

## Features

- Full-screen responsive canvas
- Toroidal grid (edges wrap around)
- Automatic window resize handling

## Usage

Open `index.html` in a browser.

## Customization

Edit these values in `index.html` to customize the simulation:

### Cell Size

```js
let resolution = 5;
```

Controls the size of each cell in pixels. Smaller values = more cells, larger values = bigger cells.

### Speed

Add `frameRate()` in the `setup()` function to control simulation speed:

```js
function setup() {
    createCanvas(windowWidth, windowHeight);
    frameRate(10); // 10 frames per second (default is 60)
    // ...
}
```

### Colors

**Background color** (line 68):
```js
background(0);        // black
background(30);       // dark gray
background(0, 0, 50); // dark blue (RGB)
```

**Cell fill color** (line 75):
```js
fill(255);            // white
fill(0, 255, 0);      // green (RGB)
fill('#ff6600');      // orange (hex)
```

**Cell border color** (line 76):
```js
stroke(0);            // black border
stroke(255, 0, 0);    // red border
noStroke();           // no border
```

### Cell Gap

The gap between cells is controlled in line 77:
```js
rect(x, y, resolution - 1, resolution - 1); // 1px gap
rect(x, y, resolution, resolution);          // no gap
rect(x, y, resolution - 2, resolution - 2); // 2px gap
```

### Initial Density

Control how many cells start alive (line 49):
```js
grid[i][j] = floor(random(2));        // ~50% alive
grid[i][j] = random() > 0.7 ? 1 : 0;  // ~30% alive
grid[i][j] = random() > 0.9 ? 1 : 0;  // ~10% alive
```

## Rules

Conway's Game of Life follows these rules:

1. Any live cell with fewer than 2 neighbors dies (underpopulation)
2. Any live cell with 2 or 3 neighbors survives
3. Any live cell with more than 3 neighbors dies (overpopulation)
4. Any dead cell with exactly 3 neighbors becomes alive (reproduction)

## License

MIT
