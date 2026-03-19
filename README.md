# egui Calculator

**Learn egui in Neovim — Episode 28**

Build a Calculator app using egui's Grid layout for the keypad, a display area with right-aligned text, and an operator state machine for arithmetic. Features number buttons, operator buttons, clear, percentage, and negate functionality.

## What You'll Build

A calculator with:
- Dark display panel with right-aligned number text
- 5-row button grid: C/+/-/%/÷, 7-9/×, 4-6/−, 1-3/+, 0/./=
- Orange operator buttons and gray number buttons
- Operator state machine with chained evaluation
- Decimal point handling and duplicate dot prevention
- Division by zero error display
- Percentage and negate (+/-) functions
- Wide zero button spanning two columns

## Prerequisites

- Rust installed ([rustup.rs](https://rustup.rs))
- Basic Rust knowledge (structs, enums, closures)

## Run

```bash
cargo run
```

## Key Concepts

- `egui::TopBottomPanel::top()` — fixed display area at top
- `ui.horizontal()` with `add_sized()` — button rows with consistent sizing
- `egui::Button::new().fill()` — colored buttons (orange operators, gray numbers)
- `egui::RichText::new().size().color().monospace()` — styled display text
- `egui::Frame::new().fill().corner_radius()` — dark display background
- `egui::Layout::right_to_left()` — right-aligned calculator display
- State machine pattern — `first`, `operator`, `reset_next` for chained operations
- `String` to `f64` parsing — converting display text to numbers for arithmetic

## Series

This is part of the [Learn egui in Neovim](https://www.youtube.com/@GoCelesteAI) series — 36 episodes teaching Rust GUI development with egui, coded entirely in Neovim.
