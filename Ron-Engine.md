# Ron Engine

> The framework behind the next generation of Ron.cool games.

**Status:** In Development  
**Documentation:** https://roncool.cc.cd/ron-engine-docs.html

---

## What is Ron Engine?

Ron Engine is a lightweight game framework being developed for Ron.cool.

The goal is to make it easier to build games and interactive projects without having to repeatedly create the same systems from scratch.

It is designed specifically around the needs of Ron.cool and its games.

---

## Why was it made?

As Ron.cool started getting more games, development became more complicated.

Every game needed things such as:

- Game loops
- Input handling
- Rendering
- UI
- Game states
- Audio
- Effects
- Entity management
- Save data
- Debugging tools

Instead of rebuilding these systems for every project, Ron Engine aims to provide reusable systems that games can build on.

---

## Main Goals

Ron Engine is being developed around a few main ideas:

### Simple

The engine should be easy to understand and work with.

### Lightweight

Games should not need a massive framework just to run.

### Reusable

Systems should be reusable between different Ron.cool projects.

### Web-focused

The engine is designed with browser-based games in mind.

### Expandable

New features can be added as Ron.cool grows.

---

## Engine Structure

A typical project is intended to be organised around the engine and the game itself.

```text
project/
│
├── index.html
├── game.js
├── style.css
│
├── engine/
│   ├── core/
│   ├── input/
│   ├── rendering/
│   ├── audio/
│   └── utilities/
│
└── assets/
    ├── images/
    ├── audio/
    └── data/