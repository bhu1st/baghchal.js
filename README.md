# Baghchal.js

An independent, lightweight JavaScript library and HTML5 Canvas renderer for the traditional Nepali board game **Baghchal** (Tigers & Goats), powered by the **Online Baghchal Exchange (OBX)** notation standard ([bhu1st/obx](https://github.com/bhu1st/obx)).

---

## 🌟 Key Features

* **OBX Notation Support**: Parses and outputs standard OBX strings representing any game state.
* **HTML5 Canvas Renderer**: Renders the 5×5 Baghchal board dynamically into any HTML container element with customizable themes.
* **Mouse & Keyboard / D-Pad Input**: Built-in click/tap point selection and keyboard/remote cursor navigation (`Arrow`/`WASD` + `Enter`/`Space`).
* **Smart Move & OBX Bot Generators (`nextMove`, `nextMoveObx`)**: Calculates legal moves and updated OBX states using capture priority and 1-ply lookahead.
* **Win Condition Detection (`isWin`, `checkGameStatus`)**: Detects Tiger victories (5+ captures) and Goat victories (all Tigers trapped).
* **Particle Explosion Animations**: Displays looping red blood particle explosion effects on nodes where Goat captures occur.
* **Piece Count Validation**: Automatically validates game piece limits (max 4 Tigers, max 20 total Goats) and surfaces descriptive warnings for invalid state strings.
* **Zero Dependencies**: Pure Vanilla JavaScript (UMD for Browser `<script>`, CommonJS, and AMD) with zero external runtime dependencies.

---

## 🚀 Quick Start

### 1. Include the Library

Include [`baghchal.js`](baghchal.js) in your HTML document:

```html
<script src="baghchal.js"></script>
```

### 2. Add a Target Container

```html
<div id="myBaghchalBoard"></div>
```

### 3. Initialize the Board

```javascript
// Initialize board with an OBX state string
const game = new Baghchal('#myBaghchalBoard', 'TXXXT/XXXXX/XXGXX/XXXXX/TXXXT t @19 c0 mC3', {
    width: 420,
    height: 420,
    loopCaptureAnimation: true,
    showStateInfo: true
});
```

---

## 📖 Usage Examples

### Example 1: Generate Next Recommended Move

```javascript
// Calculate next move for the active player (Tiger or Goat)
const recommendedMove = game.nextMove();
console.log("Recommended Move:", recommendedMove); // e.g. "mA1C3"
```

Or call the static move generator directly without rendering a DOM board:

```javascript
const obx = "TXXXT/XGXXX/XXXXX/XXXXX/TXXXT g @19 c1 mA1C3";
const nextMove = Baghchal.nextMove(obx);
console.log("Next Move:", nextMove);
```

### Example 2: Parse OBX State & Access Details

```javascript
const state = Baghchal.parseOBX("TXXXT/XGXXX/XXXXX/XXXXX/TXXXT g @19 c1 mA1C3");

console.log("Turn:", state.turn);                // "goat"
console.log("Tigers Count:", state.tigerCount);  // 4
console.log("Goats Unplaced:", state.goatsToPlace); // 19
console.log("Captured Goats:", state.capturedGoats); // 1
console.log("Is Valid State:", state.isValid);   // true
```

### Example 3: Tiger Capture Move with Live Particle Loop

When an OBX string contains a capture move notation (e.g. `mA1C3` jumping over `B2`), `Baghchal.js` automatically renders a looping particle explosion on the captured node (`B2`):

```javascript
// Tiger at A1 jumps over B2 eating Goat, landing at C3
game.setObx("TXXXT/XGXXX/XXXXX/XXXXX/TXXXT g @19 c1 mA1C3");
```

### Example 4: Invalid Piece Count Warning

If an OBX string exceeds maximum allowed game piece limits (max 4 Tigers, max 20 Goats):

```javascript
const game = new Baghchal('#myBaghchalBoard', 'TTTTT/GGGGG/GGGGG/GGGGG/TGGGT g @5 c5 -');
// Renders warning banner: "⚠️ Warning: Invalid number of allowed game pieces!"
```

### Example 5: Interactive Player vs. Tiger Bot

```javascript
const game = new Baghchal('#myBaghchalBoard', 'TXXXT/XXXXX/XXXXX/XXXXX/TXXXT g @20 c0 -', {
    acceptMouseInput: true,
    acceptKeyboardInput: true,
    onPlayerMove: (nextObx) => {
        const status = game.checkGameStatus();
        if (status.gameOver) {
            console.log(status.message);
            return;
        }
        // Let Tiger Bot compute the next full OBX state
        const botObx = game.nextMoveObx();
        if (botObx !== '-') {
            game.setObx(botObx, { preserveCursor: true });
            const botStatus = game.checkGameStatus();
            if (botStatus.gameOver) console.log(botStatus.message);
        }
    },
    onInvalidMove: () => {
        console.log('Invalid move selected');
    }
});
```

---

## 🛠️ API Reference

### `new Baghchal(container, obxString, options)`

Creates and mounts a Baghchal canvas board instance into `container`.

#### Options:

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `width` | `number` | `420` | Board canvas width in pixels |
| `height` | `number` | `420` | Board canvas height in pixels |
| `loopCaptureAnimation` | `boolean` | `true` | Loops particle explosion on capture moves |
| `showStateInfo` | `boolean` | `true` | Displays OBX state info box below canvas |
| `accentColor` | `string` | `"#ffff00"` | Info box text accent color |
| `acceptMouseInput` | `boolean` | `false` | Enables mouse/touch click interaction on the board |
| `acceptKeyboardInput` | `boolean` | `false` | Enables keyboard (`Arrows`/`WASD` + `Enter`/`Space`) navigation and cursor box |
| `onPlayerMove` | `function` | `null` | Callback `(nextObx) => {}` invoked when the player makes a valid move |
| `onInvalidMove` | `function` | `null` | Callback `() => {}` invoked on invalid point selection/move |
| `theme` | `object` | `DEFAULT_THEME` | Theme colors, paddings, custom image URLs/elements, and selection highlight colors |

#### Instance Methods:

* **`game.setObx(obxString, opts)`**: Updates the board state to a new OBX string, clears active selection, unlocks input, and optionally preserves keyboard cursor (`{ preserveCursor: true }`).
* **`game.applyLocalState(obxString)`**: Parses and updates the current board state & info box locally.
* **`game.setTheme(newTheme)`**: Merges theme overrides (`bgColor`, `lineColor`, `labelColor`, `canvasBorderColor`, etc.) and reloads images.
* **`game.setCanvasSize(width, height)`**: Resizes the canvas and info container dynamically.
* **`game.setAcceptMouseInput(enabled)`**: Enables or disables mouse/touch board input at runtime.
* **`game.setAcceptKeyboardInput(enabled)`**: Enables or disables keyboard cursor rendering and navigation at runtime.
* **`game.setInputLocked(locked)`**: Temporarily locks or unlocks player input (e.g., while waiting for a bot or after game over).
* **`game.handleKeyDown(event)`**: Manually forwards a keyboard event to the cursor/selection handler (automatically wired to `document` when mounted, with duplicate-event protection).
* **`game.nextMove()`**: Returns the next calculated move notation (e.g., `"mA1C3"`).
* **`game.nextMoveObx()`**: Calculates the next move using 1-ply capture/threat lookahead and returns the resulting full OBX string (or `"-"` if no legal moves exist).
* **`game.parseObxMove(obxString)`**: Calls `setObx(obxString)` and returns the parsed state object.
* **`game.getBoard()`**: Returns the current parsed board state object.
* **`game.checkGameStatus()`**: Evaluates win conditions and returns `{ gameOver, winner, reason, message }`.
* **`game.destroy()`**: Detaches keyboard listeners, stops rendering, and clears the container.

#### Static Helper Methods:

* **`Baghchal.parseOBX(obxString)`**: Parses an OBX string into state objects.
* **`Baghchal.nextMove(obxOrState)`**: Computes the next best move notation.
* **`Baghchal.nextMoveObx(obxOrState)`**: Computes the next best move and returns the full updated OBX string.
* **`Baghchal.isWin(obxOrState)`**: Checks whether the game is over (`{ gameOver, winner, reason, message }`).
* **`Baghchal.coordToIndex("C3")`**: Converts coordinate `C3` to grid index `12`.
* **`Baghchal.indexToCoord(12)`**: Converts grid index `12` to coordinate `C3`.
* **`Baghchal.isConnected(i, j, points)`**: Checks adjacency/connection between two grid points.
* **`Baghchal.getJump(fromIdx, toIdx, points)`**: Calculates jump midpoint index for tiger captures.
* **`Baghchal.DEFAULT_THEME`**: Default theme configuration object.

---

## ♟️ OBX Notation Format

The **Online Baghchal Exchange (OBX)** string format is structured as:

`[Board Grid] [Turn] @[Unplaced Goats] c[Captured Goats] [Last Move]`

### Components:
* **Board Grid**: 5 rows separated by `/`. `T` = Tiger, `G` = Goat, `X` = Empty.
* **Turn**: `g` for Goat turn, `t` for Tiger turn.
* **@[Unplaced]**: Remaining goats to place (e.g. `@20` down to `@0`).
* **c[Captured]**: Number of goats captured by Tigers (e.g. `c0` to `c5`).
* **Last Move**: Notation of previous move (e.g. `mC3` for placement, `mA1C3` for jump/move, or `-` for initial).

---

## 🎨 Interactive Demos

* **[play.html](play.html)**: Playable Player (Goat) vs. Tiger Bot game with mouse/touch and keyboard/D-Pad navigation, undo, themes, and move history.
* **[demo.html](demo.html)**: Interactive OBX Playground, Live Theme Customizer & Move Generator.
* **[learn.html](learn.html)**: 5-Lesson Interactive Rules & Capture Tutorial with clickable OBX examples.

---

## 📜 License

[Apache 2.0 License](LICENSE) • Copyright (c) 2026 Bhupal Sapkota
