
# 📘 JS Programming Notes: From Scratch to Games

A plain, no-jargon guide to learning JavaScript. Use this reference sheet to understand how code actually moves data, runs loops, and talks to your web browser.

---

### 1. The Core Sandbox (Variables)
Variables are just boxes that hold information. In JavaScript, you do not need to say what *type* of data is going inside the box. You just create it.

*   `const`: A box that is locked. The data inside can **never** change.
*   `let`: An open box. You can change the data inside whenever you want.

```javascript
const name = "Zombo";      // Locked text (String)
let health = 100;          // A number that goes down when hit
let isHostile = true;      // True/False state (Boolean)

health = 90;               // This works fine!
name = "Steve";            // Error! You cannot change a locked const.
```

---

### 2. The Text Workers (String Manipulation)
When your game reads script lines like `func: wait(30)`, it sees them as text sequences called **Strings**. You need basic tools to inspect and modify them.

*   `length`: Tells you exactly how many letters/characters are in the text box.
*   `startsWith()`: Checks if the text begins with specific letters (**Case-Sensitive**).
*   `includes()`: Looks inside the text box to see if a certain word is hidden inside.

```javascript
let line = "func: openEditor";

console.log(line.length);            // Output: 16
console.log(line.startsWith("func")); // Output: true
console.log(line.startsWith("Func")); // Output: false (Case matters!)
console.log(line.includes("Editor")); // Output: true
```

---

### 3. Cleaning the Text (Sanitation)
When players or files add extra spaces or trailing punctuation, your engine needs to scrub them clean before reading the commands.

*   `trim()`: Instantly deletes any accidental empty spaces on the outer edges.
*   `replace()`: Finds a target character and swaps it out for something else.

```javascript
let scriptLine = "  ent: Version='READYCORE' ;  ";

let clean = scriptLine.trim();      // Result: "ent: Version='READYCORE' ;"
let final = clean.replace(" ;", ""); // Result: "ent: Version='READYCORE'"
```

---

### 4. Cutting & Repeating (Arrays, Split, & Loops)
An **Array** is just a clean, ordered shopping list of values wrapped in square brackets `[]`. 

*   `split()`: Chops a giant block of text into an array list wherever a symbol appears.
*   `forEach()`: A loop worker that automatically takes every item off your list, one by one, and runs your custom code on it.

```javascript
// A giant multi-line text string
const fileData = "Line One\nLine Two\nLine Three";

// Cut the text everywhere a new line (\n) happens
const textList = fileData.split('\n'); // Result: ["Line One", "Line Two", "Line Three"]

// Loop through your list one by one automatically
textList.forEach((lineText) => {
    console.log("Processing: " + lineText);
});
```

---

### 5. Smart Decisions (Conditionals)
Conditionals use `if` and `else` statements to run certain chunks of code only when specific game criteria are met.

```javascript
let playerWeight = 50;
let enemySlapForce = 99.95;

if (enemySlapForce > 90 && playerWeight < 100) {
    console.log("Player is launched into orbit!");
} else if (enemySlapForce > 10) {
    console.log("Normal knockback applied.");
} else {
    console.log("No movement.");
}
```

---

### 6. Code Blueprints (Functions)
Functions are labeled machines that save you from typing the same logic over and over. You feed them inputs, they do the work, and they give you a result.

```javascript
// 1. Build the machine and tell it what inputs it needs
function calculateDamage(baseForce, multiplier) {
    let finalDamage = baseForce * multiplier;
    return finalDamage; // Sends the number back out
}

// 2. Turn the machine on by calling it
let zomboAttack = calculateDamage(10, 2); 
console.log(zomboAttack); // Output: 20
```
# 📐 JS Programming Notes: 3D Canvas & Graphical Interfaces

A plain, no-jargon guide to rendering shapes on a screen. Use this reference sheet to understand how JavaScript controls the browser's drawing engine to plot points and draw custom models without external game engines.

---

### 1. The Screen Canvas (Initializing the Viewport)
To draw visuals, JavaScript needs a canvas element. The **2D Context (`ctx`)** acts as your digital paint brush. It controls pixel data, background screens, and drawing operations.

```javascript
// 1. Target the canvas element in the webpage layout
const canvas = document.querySelector("canvas");
const ctx = canvas.getContext("2d");

// 2. Set the canvas width and height to match the full browser window
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

// 3. Clear the canvas frame (Run this at the start of every render tick)
ctx.fillStyle = "#7ec0ee"; // Sky Blue paint color
ctx.fillRect(0, 0, canvas.width, canvas.height); // Fills screen from coordinate (0,0)
```

---

### 2. Plotting Solid Polygons (Drawing Triangle Faces)
To build surfaces for custom `.mbtri` models, guide the virtual pen to specific X and Y canvas coordinates, trace a vector path, and fill the closed loop with color.

```javascript
/**
 * Traces three vector points and fills the bounded space
 */
function drawModelFace(x1, y1, x2, y2, x3, y3, hexColor) {
    ctx.fillStyle = hexColor; // Set the surface paint color
    ctx.beginPath();          // Put the drawing pen down onto the canvas
    
    ctx.moveTo(x1, y1);       // Anchor the pen at Vertex Point 1
    ctx.lineTo(x2, y2);       // Draw a straight line directly to Vertex Point 2
    ctx.lineTo(x3, y3);       // Draw a straight line directly to Vertex Point 3
    
    ctx.closePath();          // Automatically trace a line from Point 3 back to Point 1
    ctx.fill();               // Apply the solid fill color inside the path boundaries
}

// Usage Example: Draws a green 3D vector block surface face
drawModelFace(500, 200, 400, 450, 600, 450, "#228b22");
```

---

### 3. Outlining Wireframes (Drawing Vector Borders)
To give voxel blocks or mobs a sharp, clean finish, use outline strokes to map structural wireframes or draw segment borders over your filled polygon coordinates.

```javascript
/**
 * Draws a sharp line connection between two coordinate anchors
 */
function drawWireframeEdge(startX, startY, endX, endY, borderThickness) {
    ctx.strokeStyle = "#000000";       // Set line color to solid black
    ctx.lineWidth = borderThickness;   // Set the stroke border width in pixels
    ctx.beginPath();
    
    ctx.moveTo(startX, startY);         // Anchor line start point
    ctx.lineTo(endX, endY);             // Target line end point
    
    ctx.stroke();                      // Trace the outline on the canvas board
}
```

---

### 4. Screen Responsiveness (The Resize Observer)
When a browser tab gets resized, the canvas resolution will stretch and warp the drawn points. Use an event listener to dynamically snap your layout resolution back to absolute window dimensions.

```javascript
// Watch for browser window changes and automatically update pixel matrices
window.addEventListener("resize", () => {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
    
    // Optional: Redraw background color instantly to prevent flash flickering
    ctx.fillStyle = "#7ec0ee";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
});
```

# Golang

Go (Golang) is a simple, fast, and typed programming language. It uses packages, explicit types, and garbage collection. Code compiles into a single binary. It supports fast concurrent tasks with goroutines and channels instead of heavy threads.

### Basic Structure
* **Package declaration**: Every file starts with `package name`. Use `package main` for executable programs.
* **Imports**: Import code using `import "fmt"` or grouped in parentheses.
* **Main function**: Execution starts in `func main()`.

### Variables and Constants
* **Declaration with type**: `var x int = 10`
* **Type inference**: `var x = 10`
* **Short declaration**: `x := 10` (inside functions only)
* **Multiple variables**: `a, b := 1, 2`
* **Constants**: `const Pi = 3.14`

### Basic Types
* **Boolean**: `bool` (`true`, `false`)
* **Integers**: `int`, `int8`, `int16`, `int32`, `int64`, `uint`, etc.
* **Floats**: `float32`, `float64`
* **Complex**: `complex64`, `complex128`
* **Byte/Rune**: `byte` (alias for `uint8`), `rune` (alias for `int32` for Unicode points)
* **String**: `string` (immutable, backticks \` for raw strings)

### Control Flow
* **If-else**: 
  ```go
  if x > 0 {
      // code
  } else {
      // code
  }
  ```
  *(Can include an init statement: `if v := f(); v < 0 { }`)*
* **For loop**: Go only has `for`.
  * Standard: `for i := 0; i < 10; i++ { }`
  * While style: `for x < 10 { }`
  * Infinite: `for { }`
  * Range: `for index, value := range slice { }`
* **Switch**: No automatic fallthrough.
  ```go
  switch os {
  case "linux":
      // code
  default:
      // code
  }
  ```

### Functions
* **Basic function**: `func add(a int, b int) int { return a + b }`
* **Shared types**: `func add(a, b int) int { return a + b }`
* **Multiple returns**: `func swap(x, y string) (string, string) { return y, x }`
* **Named returns**: `func split(sum int) (x, y int) { x = sum * 4; return }`
* **Variadic functions**: `func sum(nums ...int) int { }`

### Data Structures
* **Arrays**: Fixed size. `var a [5]int` or `a := [3]int{1, 2, 3}`
* **Slices**: Dynamic size, views into arrays. `s := []int{1, 2, 3}` or `make([]int, len, cap)`
* **Maps**: Key-value pairs. `m := make(map[string]int)` or `m := map[string]int{"k": 1}`

### Pointers and Structs
* **Pointers**: `var p *int = &x` (reference), `*p = 10` (dereference). No pointer arithmetic.
* **Structs**: Typed collections of fields.
  ```go
  type Person struct {
      Name string
      Age  int
  }
  ```
  * Creation: `p := Person{Name: "Alice", Age: 30}`

### Methods and Interfaces
* **Methods**: Functions with a receiver argument.
  ```go
  func (p Person) Greet() { fmt.Println(p.Name) }
  ```
* **Interfaces**: Named collection of method signatures.
  ```go
  type Greeter interface {
      Greet()
  }
  ```
  *(Implicit satisfaction: No `implements` keyword needed.)*

### Concurrency
* **Goroutines**: Lightweight threads. `go doSomething()`
* **Channels**: Typed conduits for synchronization and data passing.
  * Creation: `ch := make(chan int)`
  * Send/Receive: `ch <- 1` and `v := <-ch`
* **Select**: Wait on multiple channel operations.
  ```go
  select {
  case msg := <-ch1:
      // code
  case ch2 <- 2:
      // code
  default:
      // code
  }
  ```

### Error Handling
* Go treats errors as values. No `try/catch`.
  ```go
  result, err := doSomething()
  if err != nil {
      return err
  }
  ```

