# Event deduplication and aggregation

## Problem

Implement a single-threaded, in-memory service that processes customer events, prevents duplicate ingestion, and provides aggregate event statistics.

Each event contains:

- `eventId`: a globally unique event identifier.
- `customerId`: the customer associated with the event.
- `eventType`: the type of event.
- `timestamp`: the time at which the event occurred. This is metadata only; events may arrive out of timestamp order.

### Required operations

```java
void processEvent(Event event)
int getEventCount(String customerId, EventType eventType)
List<EventType> getTopEventTypes(String customerId, int k)
```

`processEvent` ingests an event. If its event ID has already been processed, ignore it, even if its other fields differ from the previously accepted event. Otherwise, accept it and update the associated customer statistics. Deduplication applies across all customers and event types for the lifetime of the service.

`getEventCount` returns the number of unique events processed for the specified customer and event type. Return zero if no matching events exist.

`getTopEventTypes` returns up to `k` event types recorded for the specified customer, ordered by descending event count. Break ties alphabetically by event type name. Return an empty list if the customer has no recorded events. If fewer than `k` types have been recorded, return all of them; exclude types with zero events.

### Constraints and validation

- The service is single-threaded and initially empty. Persistence and concurrent access are outside the scope of this question.
- Retain accepted event IDs for lifetime deduplication; duplicate IDs must not change aggregate counts.
- Timestamps do not affect acceptance, deduplication, counts, or ordering of query results.
- An invalid event must be rejected without modifying any stored state, including reserving its ID. Validate the event before checking whether its ID is a duplicate.
- For this standalone reference, an event is invalid if it is null, either identifier is null or blank, or its event type or timestamp is null. Reject it with `IllegalArgumentException`. Other timestamp values are valid, and nonblank identifiers are compared exactly, without trimming or case folding.
- Query customer IDs must be nonnull and nonblank, query event types must be nonnull, and `k` must be positive. Reject invalid query arguments with `IllegalArgumentException`.
- Assume aggregate counts fit in a Java `int`. Query operations and changes to returned lists must not modify stored state.

The null/blank checks, exception type, and count bound above make validation explicit for this reference; they are clarifications of requirements left unspecified in the reconstructed question.

## Java types

```java
public record Event(
    String eventId,
    String customerId,
    EventType eventType,
    java.time.Instant timestamp
) {}

public enum EventType {
    LOGIN, PURCHASE, PAGE_VIEW
}
```

These event types are sufficient for the examples. Order tied results by `EventType.name()`, not enum declaration order. No particular internal representation or sorting implementation is required.

## Examples

Process the following events in order. Each has a valid timestamp, omitted from the table because it does not affect the results.

| Event ID | Customer | Event type |
| --- | --- | --- |
| E1 | C1 | LOGIN |
| E2 | C1 | PURCHASE |
| E3 | C1 | LOGIN |
| E2 | C1 | PURCHASE |
| E4 | C2 | PAGE_VIEW |
| E5 | C1 | PAGE_VIEW |

```java
getEventCount("C1", LOGIN)     // 2
getEventCount("C1", PURCHASE)  // 1
getEventCount("C2", LOGIN)     // 0
getEventCount("unknown", LOGIN) // 0

getTopEventTypes("C1", 2)      // [LOGIN, PAGE_VIEW]
getTopEventTypes("C1", 3)      // [LOGIN, PAGE_VIEW, PURCHASE]
getTopEventTypes("C1", 10)     // [LOGIN, PAGE_VIEW, PURCHASE]
getTopEventTypes("unknown", 2) // []
```

The second occurrence of `E2` is ignored. `PAGE_VIEW` precedes `PURCHASE` because both have one event and ties are alphabetical.

After this sequence, a valid event with ID `E1`, customer `C2`, and type `PURCHASE` is also ignored: IDs are global, so C2's purchase count remains zero. An invalid event with a new ID must leave the service unchanged; a later valid event using that ID can still be accepted.

## Calibration notes

This is a stateful service implementation problem. Its core competencies are membership tracking for lifetime deduplication and keyed aggregation across customers and event types. Sets and maps are fundamental to the reference's intended approach; lists support result construction, and sorting supports deterministic query ordering. Nested maps are one possible organization of the aggregate state, not a required representation.

Use this reference to calibrate those basic data-structure skills and approximate implementation effort. Generated questions need not ingest events, deduplicate IDs, maintain a service, or return ranked results. Vary the underlying task while keeping the requested category central. Do not turn the exercise into persistence, distributed processing, concurrency, or an advanced priority-queue problem.

## Source

Reconstructed by Christopher Jordan from an earlier discussion titled “Exercise 4: Event Deduplication and Aggregation,” with `ingestEvent` renamed to `processEvent`. The supplied example was newly constructed; the original conversation URL and verbatim statement were not available. The complete reference is included here so the plugin does not depend on that conversation.
