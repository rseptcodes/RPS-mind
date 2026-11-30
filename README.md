# 🧠 RPS Mind: Vanilla JS AI

A lightweight, event-driven Rock Paper Scissors game built from scratch with Vanilla JavaScript, a custom Pub/Sub EventBus, and an adaptive CPU opponent.

![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Algorithms](https://img.shields.io/badge/Study-Algorithms-blue?style=for-the-badge&logo=github)



This project is a functional Rock Paper Scissors game developed entirely with Vanilla JavaScript. It explores software architecture concepts such as event-driven communication, state management, modular code organization, and basic adaptive AI logic without relying on external frameworks.

The CPU opponent tracks player moves and transitions in an in-memory history, weighting recent turns (`1 / (turnAgo + 1)`) to predict the player's next move and choose a counter.
-
## ✨ Features

* Event-Driven Architecture: A custom "EventBus" based on the Publish/Subscribe pattern manages communication between game logic, player input, AI decisions, and UI updates, keeping the main components loosely coupled.
* Modular Game State: The "gameState" object centralizes move validation, round state, and game rules, separating gameplay logic from DOM manipulation.
* Adaptive CPU Opponent: The "decisionEngine" stores player and CPU moves with a `turnAgo` counter and combines most-played move lookup with next-move transition probabilities weighted by recency.
* Move Prediction & Counter Logic: Uses a predefined counter table to determine which move beats the predicted player choice: Paper beats Rock, Scissors beats Paper, and Rock beats Scissors.
* Game Result Detection: Automatically evaluates both moves and identifies wins, losses, and draws according to the classic Rock Paper Scissors rules.
* CPU Thinking State: The AI uses an asynchronous delay to simulate decision-making, triggering a dedicated thinking state before revealing its move.
* Dynamic AI Reactions: The UI changes the CPU's reaction icon according to the current game state, including wins, losses, draws, thinking, and additional planned state icons.
* Interactive UI: Player input is handled through dedicated buttons, with controls temporarily disabled while the CPU is processing its move.
* Dynamic DOM Helpers: A collection of reusable utility functions handles element creation, button generation, icons, temporary messages, overlays, and CSS animations.
* Temporary CSS Animations: Uses "animationend" events to remove animation classes after their execution, allowing visual feedback to be triggered dynamically.
* Game Reset: The current round state can be cleared through a reset event, allowing the game to start another round while preserving the AI's move history during the session.

## 🧠 AI Decision Engine

The CPU uses a history-based heuristic and weighted transition probability rather than machine learning.

Its decision process works by:

1. Recording the player's selected move with `turnAgo` set to `1` and incrementing `turnAgo` on round outcomes.
2. Analyzing the player's move history to find the most played move (`analyzeMemory`).
3. Estimating next-move probabilities (`verifyNextMoveProbability` and `verifyProbability`) from past transitions after that move, weighted by `1 / (turnAgo + 1)` via `helperFunctions.calculateProbability`.
4. Looking up the corresponding counter-move (`counters`) or falling back to a random move.
5. Simulating a thinking period before revealing its choice.

## 🏗️ Architecture

The codebase is organized around a few main components:

* "mainConfig": Initializes the application by registering the main EventBus subscriptions and connecting game events to UI updates.
* "eventBus": Handles event subscriptions, unsubscriptions, and event emission, allowing different components to communicate without direct dependencies.
* "gameState": Manages the current round, validates moves, stores the last actions, and evaluates the game rules.
* "decisionEngine": Handles the CPU's move history and `turnAgo` tracking, analyzes player behavior and transition probabilities, and selects its next move.
* "ui": Manages DOM references, player input, displayed text, button states, and CPU reactions.
* "helperFunctions": Provides reusable utilities for DOM creation, asynchronous delays, temporary CSS classes, overlays, and probability calculations.

## 🛠️ Technologies Used

* Vanilla JavaScript (ES6+): Core game logic, EventBus implementation, AI decision engine, asynchronous operations, and DOM manipulation.
* CSS3: Visual styling, animations, UI transitions, and responsive layout.
* HTML5: Structural foundation for the game interface.
* Font Awesome: Icon classes used for the CPU's reactions and interface elements.

---

## 🚧 Current Limitations

The project is functional, but several parts are still experimental or incomplete:

* Incomplete UI: The current interface handles the essential gameplay interactions, but still needs visual refinement, better organization, and additional interface elements.
* Experimental CPU Strategy: The opponent currently relies on most-played move lookup plus recency-weighted next-move probability without combining multiple strategies or deeper behavioral modeling.
* Code Organization: Although the application is divided into logical objects, the code can be further reorganized to improve readability, maintainability, and separation of responsibilities.

## 🚀 Future Improvements

* Enhanced AI Decision Engine: Introduce more sophisticated prediction strategies, refined probability decisions, and behavioral analysis to make the CPU less predictable and more challenging.
* Weighted Move History: Expand recency weighting (`turnAgo`) across broader decision logic and tune how historical turns influence predictions.
* Improved UI/UX: Redesign the interface with a more polished visual identity, smoother transitions, better feedback, and a more complete gameplay experience.
* Custom CPU Animations: Replace the current icon-based reactions with custom SVG illustrations for different CPU states and personalities.
* Mobile Responsiveness: Refine the layout and interaction behavior to provide a consistent experience across desktop and mobile devices.
* Code Refactoring: Improve naming conventions, split responsibilities into smaller modules, remove unused utilities, and make the codebase easier to understand and extend.
* Game Flow Improvements: Add a more complete round lifecycle.
* Persistent Statistics: Introduce a statistics system to track wins, losses, draws, and player behavior across sessions using browser storage.

---

This project is an ongoing experiment in Vanilla JavaScript architecture and basic adaptive decision-making. The goal is to gradually evolve it into a more polished game while improving the underlying code structure and making the CPU opponent smarter.
