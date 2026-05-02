# Custom Enumerables Project

Reimplementing Ruby's Enumerable methods from scratch to understand how blocks, `yield`, and iteration really work.

---

## Core Concepts

**`yield`** hands execution to the block and returns its result.
**`block_given?`** prevents a `LocalJumpError` when no block is passed.
**`enum_for`** returns an Enumerator when called without a block.
**`self`** inside an Array instance method is the array itself.

---

## Methods & Patterns

| Method | What it does | Key detail |
|---|---|---|
| `my_each` | Iterates, returns original array | `yield` executes the block |
| `my_select` | Keeps elements where block is truthy | `result << self[i] if yield(self[i])` |
| `my_map` | Transforms every element | `result << yield(self[i])` — no `if` |
| `my_all?` | True if block is truthy for all | `return false unless yield(self[i])` |
| `my_any?` | True if block is truthy for any | `return true if yield(self[i])` |
| `my_none?` | True if block is falsy for all | `return false if yield(self[i])` |
| `my_count` | Counts elements where block is truthy | Counter, not an array |
| `my_inject` | Reduces to single value | Block takes two args: accumulator + element |

---

Ruby calls `#to_proc` on the symbol, converting it into a block automatically.
