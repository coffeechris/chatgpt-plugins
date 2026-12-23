# Order fulfillment

## Problem

A warehouse receives customer orders and inventory batches for a single product. You are given two lists of positive integers:

- `orders`: quantities requested by customers.
- `batches`: quantities available in inventory batches.

Fulfill orders in the order received and consume inventory batches in the order listed. An order may consume multiple batches, and a batch may fulfill multiple orders.

Return a list of allocations identifying the zero-based order index, batch index, and quantity allocated. Report allocations in the order they are made. If inventory runs out, return all allocations made, including any partial fulfillment.

## Example

```text
orders  = [5, 8, 3]
batches = [7, 4, 10]
```

Expected output:

```text
[
    Allocation(0, 0, 5),
    Allocation(1, 0, 2),
    Allocation(1, 1, 4),
    Allocation(1, 2, 2),
    Allocation(2, 2, 3)
]
```

The first order consumes five units from batch zero. The second consumes the remaining two units of batch zero, all four units of batch one, and two units of batch two. The third consumes three more units from batch two.

## Java method signature

```java
record Allocation(int orderIndex, int batchIndex, int quantity) {}

public List<Allocation> fulfill(
    List<Integer> orders,
    List<Integer> batches
)
```

## Interviewer notes

The primary competency is coordinated traversal of two lists using independent indexes and remaining quantities. The relationship between the lists is not one-to-one: either side may advance without the other advancing.

Use this example to calibrate traversal, index/state management, result construction, and approximate challenge level. Generated list or array questions may have different tasks and reasoning. They need not consume quantities, allocate between two inputs, or return allocation records. The important requirement is that list or array manipulation remains central to the solution.

For this reference, the expected reasoning is to track a current position and remaining quantity on each side, allocate the smaller remainder, and advance each side when exhausted. With efficient sequential access, time is O(n + m), where n and m are the input lengths. Auxiliary traversal state is O(1), excluding the output. Output space is O(k), where k is the number of allocations. This describes the reference solution, not a required algorithm for generated questions.

Useful cases include exact exhaustion on both sides, one order spanning batches, one batch serving multiple orders, insufficient inventory, and surplus inventory. The original question does not specify numeric limits or empty-list behavior; define these in generated questions if relevant. Do not impose an input-mutation rule that was not stated.

## Source

Developed with Christopher Jordan in the [basic data structures conversation](https://chatgpt.com/c/6b24b03a-1490-83e8-8a71-8bb5156a9d4e) in the Interview Practice Coding project. The problem statement and example above are included so the plugin does not depend on access to that conversation.
