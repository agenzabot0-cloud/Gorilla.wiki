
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
