# 🥁 Virtual Drum Kit (Vanilla JS)

A clean, interactive web application that simulates a real-world drum kit layout. Developed as part of **The Complete Full-Stack Web Development Bootcamp**, this project focuses on dynamic event mapping (bridging both mouse pointer clicks and physical hardware keystrokes), asynchronous UI state lifecycle management, and dynamic audio streaming using the browser's native Web Audio API.

---

## 📂 Project Structure

The repository is organized into the following source files and assets:

```text
├── index.html       # DOM structure containing the interactive drum pads
├── styles.css       # Visual presentation, asset backgrounds, and animation state classes (.pressed)
├── index.js         # Core business logic and event controllers in Vanilla JS
├── sounds/          # Directory containing high-fidelity instrument audio samples (.mp3)
│   ├── tom-1.mp3
│   ├── tom-2.mp3
│   ├── tom-3.mp3
│   ├── tom-4.mp3
│   ├── snare.mp3
│   ├── crash.mp3
│   └── kick-bass.mp3
└── images/          # Graphical assets mapped as button backgrounds (.png)
    ├── tom1.png
    ├── tom2.png
    ├── tom3.png
    ├── tom4.png
    ├── snare.png
    ├── crash.png
    └── kick.png
```

## 🖼️ Screenshot
Below is the screenshot showcasing the final implementation of the website:
![Desktop Layout Preview](drum-kit-website)

### Active States & Hover Effects
Pointer Clicks: Demonstration of immediate background scaling transitions and layer adaptations when selecting individual instruments using mouse inputs.

Hardware Trigger States: Demonstration of structural animation bindings toggled instantly across matching buttons when the physical keyboard interceptor registers matching characters.

Micro-interactions: Showcases precise dynamic box-shadow modifiers (.pressed) applied for exactly 100 milliseconds to simulate a physical instrument rebound effect without any layout shift.
---
## ⚙️ Core Architecture & Technical Implementation
1. Unified Event Pipelines (The DRY Principle)
The application eliminates code duplication by isolating user interaction capture from the actual executing logic. Sounds and animations are triggered seamlessly through two entirely separate physical input streams:

Graphical User Interface (Clicks): A standard for loop iterates through the dynamic node matrix (document.querySelectorAll(".drum")), binding an asynchronous "click" handler to each target. The active element is identified inside the callback scope via the this.innerHTML keyword token.

Hardware Interface (Keystrokes): A global, window-wide interceptor attached to the document object listens for native "keydown" events, capturing the absolute character value through the event.key property payload.

Both input streams extract a single matching character identifier (e.g., 'w', 'a', 's') and route the token into two unified core endpoints: makeSound(key) and buttonAnimation(currentKey).

2. High-Density Conditional Routing (switch)
Inside the makeSound(key) processor engine, an optimized conditional switch control loop replaces complex, resource-heavy nested if-else branching structures. The engine evaluates the target parameter and drives execution down a single, specific case lane. Each condition is explicitly terminated by a break command to block execution pollution (fall-through). A fallback default state remains active to securely handle unmapped keystrokes.

3. Media Streaming via HTMLAudioElement
Audio assets are loaded dynamically into system memory by instantiating the browser's native new Audio('file_path') constructor pattern. This creates an internal audio element tracker node pointing directly to the target .mp3 resource file, which is then played back instantly using the asynchronous .play() method pipeline.

4. Asynchronous Animation Lifecycle Engine
Visual feedback on active drum pads is managed directly by toggling stylesheet layout layers via the DOM classList API instead of modifying unscalable inline style rules through script chains:

The buttonAnimation controller resolves the raw input character token into a valid class selector sequence using string concatenation ("." + currentKey).

The matching DOM node receives the visual class token modifier .pressed (which applies transparency values and a custom depth box-shadow in CSS).

The browser-level higher-order function setTimeout() defers the execution of the cleanup function for exactly 100 milliseconds (0.1 seconds), safely stripping the .pressed class token to simulate a physical mechanical rebound effect.
---

## 🛠️ Controller Source Code (index.js)
JavaScript
```
// 1. Detecting Mouse Clicks on the Interface Buttons (UI UI)
var numberOfDrums = document.querySelectorAll(".drum").length;

for (var i = 0; i < numberOfDrums; i++) {
  document.querySelectorAll(".drum")[i].addEventListener("click", function () {
    var buttonInnerHTML = this.innerHTML;
    makeSound(buttonInnerHTML);
    buttonAnimation(buttonInnerHTML);
  });
}

// 2. Intercepting Physical Hardware Keystrokes Globally
document.addEventListener("keydown", function(event) {
  makeSound(event.key);
  buttonAnimation(event.key);
});

/**
 * Global Audio Processing Engine - Maps an input token to a specific audio asset.
 * @param {string} key - Single character character mapping an instrument (w, a, s, d, j, k, l)
 */
function makeSound(key) {
  switch (key) {
    case "w":
      var tom1 = new Audio('sounds/tom-1.mp3');
      tom1.play();
      break;

    case "a":
      var tom2 = new Audio('sounds/tom-2.mp3');
      tom2.play();
      break;

    case "s":
      var tom3 = new Audio('sounds/tom-3.mp3');
      tom3.play();
      break;

    case "d":
      var tom4 = new Audio('sounds/tom-4.mp3');
      tom4.play();
      break;
    
    case "j":
      var snare = new Audio('sounds/snare.mp3');
      snare.play();
      break;

    case "k":
      var crash = new Audio('sounds/crash.mp3');
      crash.play();
      break;

    case "l":
      var kick = new Audio('sounds/kick-bass.mp3');
      kick.play();
      break;

    default:
      console.log("Unmapped hardware input monitored: " + key);
      break;
  }
}

/**
 * Visual UI Animation Lifecycle Controller - Applies and removes temporary style modifiers.
 * @param {string} currentKey - The active character token corresponding to the active drum pad.
 */
function buttonAnimation(currentKey) {
  var activeButton = document.querySelector("." + currentKey);
  
  // Contextual safe guard protecting against terminal console errors if unmapped keys are typed
  if (activeButton !== null) {
    activeButton.classList.add("pressed");

    // Delegating state clean-up to the browser event-loop execution thread
    setTimeout(function() {
      activeButton.classList.remove("pressed");
    }, 100);
  }
}
```
---

## 🚀 Key Takeaways & Learned Concepts
- Context Isolation (this vs event): This project highlights the clear distinction between interface boundaries and internal engine states. Inside a graphic element click observer, the keyword this maps directly to the targeted physical DOM node, exposing its structural text data (this.innerHTML). Conversely, when listening to the system globally, the event object injected into the callback function houses abstract diagnostic metrics generated entirely by the physical hardware layer (event.key).

- Asynchronous Execution Loops via setTimeout: I learned that pausing the browser's execution thread for 0.1 seconds to wait for an animation to finish would cause severe screen freezes and damage application performance. Delegating timing lifecycles to the browser's background web engine through setTimeout ensures the user interface remains fluid, non-blocking, and highly responsive.

- Separation of Concerns (MVC Architectural Patterns): The graphical presentation layer (index.html + styles.css) remains strictly isolated from the data streaming routines. The script file (index.js) functions purely as a controller layer—intercepting user interactions, modifying display classes, and feeding data directly to media outputs.