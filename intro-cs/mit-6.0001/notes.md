# MIT 6.0001 — Introduction to Computer Science and Programming in Python

- **Source:** MIT OpenCourseWare, 6.0001 (Fall 2016)
- **Started:** 2026-12
- **Completed:** —
- **Status:** 🟡 In progress

## Core Mental Models

### Lecture 1 — What is computation

- **Algorithm:** a sequence of simple steps + a flow of control (when each step runs) + a way to know when to stop.
- **Program:** a sequence of definitions (evaluated) and commands (executed by the interpreter).
- **Everything is an object.** Programs manipulate objects, and every object has a **type** that defines what you can do with it.
  - *Scalar* (no internal structure): `int`, `float`, `bool`, `NoneType` (its only value is `None`).
  - *Non-scalar* (internal structure you can access): e.g. `str`, `list`, `tuple`, `dict`. `s[0]` works because a string is a sequence.
- **Expressions evaluate to a value.** Python stores the resulting *object*, never the expression itself.
- **Variables are name bindings, not boxes.** `=` evaluates the right side first, then binds the name on the left to the resulting object. A name points to one object at a time; rebinding it doesn't change the old object.

## Things That Clicked / Misconceptions Fixed

- Before I wrote "a variable can be bound to an expression" → actually it's bound to the **value** the expression produces. In `x = 5 + 4`, Python computes `9` first and binds `x` to that object.
- `var = type(5 * 4)` binds `var` to the **type object** `int`, not to the text `"int"`. Types are objects too.
- Casting creates a **new** object, it doesn't change the original: `int(3.9)` gives `3` (truncates, doesn't round), and `x` stays a float.

## Trade-offs & Engineering Judgment

- **Failure modes / edge cases to watch for:** mutable non-scalar objects (lists, dicts) can be shared by several names, so changing it through one name changes it for all of them. Same idea as references in JavaScript.

## Problem Sets & Exercises Log

| # | Exercise | Done without AI? | Notes |
|---|---|---|---|
| 0 | Problem Set 0 | | |

## Open Questions

-
