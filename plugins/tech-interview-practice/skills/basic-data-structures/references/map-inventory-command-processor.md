# Inventory command processor

## Problem

Implement a function that processes a string of inventory commands and returns the resulting inventory.

Each command contains an operation, a product identifier, and a quantity. Commands are separated by semicolons and executed in order. All products initially have a quantity of zero.

Supported operations:

- `ADD`: increase the quantity of a product.
- `REMOVE`: decrease the quantity of a product without allowing it to become negative.
- `SET`: replace the quantity of a product.

You may assume all commands are syntactically valid. Return the final quantity for each product; the output map has no required iteration order. Zero quantities are retained in the examples.

## Examples

### Example 1

```text
Input:  ADD A 5;ADD B 3;REMOVE A 2;ADD B 4
Output: {A=3, B=7}
```

### Example 2

```text
Input:  ADD A 4;SET A 2;REMOVE A 5;ADD C 3
Output: {A=0, C=3}
```

## Java method signature

```java
public Map<String, Integer> process(String commands)
```

## Interviewer notes

The primary competency is map manipulation and state management while processing an ordered sequence of parsed commands. It is not primarily a list-traversal problem.

Generated variants should preserve sequential updates to values keyed by an identifier, including replacement and a lower bound of zero. Keep parsing straightforward; do not introduce expression evaluation, sorting, advanced data structures, or an unrelated algorithmic insight.

Expected reasoning: split the input into commands and update a map as each command is processed. With ordinary hash-map assumptions, processing is linear in the input length, with storage for distinct products plus any parsing allocations.

The original question does not specify empty-input behavior, numeric limits, or whether a product referenced only by `REMOVE` must appear in the result. Define these details explicitly in a generated question if they are relevant rather than treating them as hidden requirements.

## Source

Developed with Christopher Jordan in the [basic data structures conversation](https://chatgpt.com/c/6b24b03a-1490-83e8-8a71-8bb5156a9d4e) in the Interview Practice Coding project. The problem statement and examples above are included so the plugin does not depend on access to that conversation.
