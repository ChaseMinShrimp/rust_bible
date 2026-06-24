# Rust Book Progress

This repository documents my progress learning Rust by working through *The Rust Programming Language*, commonly known as the Rust Book.

The goal of this repo is not to show one finished application. The goal is to show consistent progress, organized practice, and a clear record of the concepts I have worked through while learning Rust from the ground up.

## Purpose

I am using this repository to:

* Track my progress through the Rust Book
* Practice Rust syntax and project structure
* Learn how Cargo manages Rust projects
* Build small chapter-based exercises
* Document what I understand as I go
* Practice using Git and GitHub as part of my learning workflow

## Repository Structure

```text
rust-bible/
  README.md
  .gitignore

  ch01_getting_started/
    hello_cargo/

  ch02_guessing_game/
    guessing_game/

  ch03_common_programming_concepts/
    variables/
```

Each chapter folder contains Rust projects or exercises related to that section of the Rust Book.

## Progress

| Chapter   | Topic                         | Status      |
| --------- | ----------------------------- | ----------- |
| Chapter 1 | Getting Started / Hello Cargo | In Progress |
| Chapter 2 | Guessing Game                 | In Progress |
| Chapter 3 | Common Programming Concepts   | In Progress |

## Projects

### Chapter 1: Getting Started

This section focuses on installing Rust, writing a basic `Hello, world!` program, and learning the basics of Cargo.

Project included:

```text
ch01_getting_started/hello_cargo
```

Concepts practiced:

* Creating a new Cargo project
* Understanding `Cargo.toml`
* Writing a basic `main.rs`
* Running a Rust program with Cargo

Useful commands:

```bash
cargo new hello_cargo
cargo run
cargo build
```

### Chapter 2: Guessing Game

This section builds a small command-line guessing game.

Project included:

```text
ch02_guessing_game/guessing_game
```

Concepts practiced:

* Reading user input
* Using external crates
* Generating random numbers
* Matching values with `match`
* Handling invalid input
* Using loops
* Comparing values with `Ordering`

### Chapter 3: Common Programming Concepts

This section covers the basic building blocks of Rust programs.

Projects included:

```text
ch03_common_programming_concepts/variables
```

Concepts practiced:

* Variables
* Mutability
* Shadowing
* Data types
* Functions
* Comments
* Control flow

## How to Run a Project

Navigate into one of the project folders and run:

```bash
cargo run
```

Example:

```bash
cd ch02_guessing_game/guessing_game
cargo run
```

## Notes

This repository is a learning record. Some projects are intentionally small because they are based on specific book examples. Individually, each project may be simple. Together, they show the process of learning Rust step by step.

I am focusing on understanding the fundamentals before moving into larger Rust projects.

## Current Focus

My current focus is building a strong foundation in Rust, especially:

* Ownership
* Borrowing
* References
* Error handling
* Structs
* Enums
* Pattern matching
* Cargo project organization

## Git Workflow

I am using Git to track my progress as I work through each section.

Typical workflow:

```bash
git status
git add .
git commit -m "Describe what changed"
git push
```

## Source

Learning material:

* *The Rust Programming Language*
