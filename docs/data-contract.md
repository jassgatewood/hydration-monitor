# Data contract

The ESP32 sends one JSON object per event. This is the format for every event.

```
{ "type": "drink" | "refill" | "bowl_removed" | "bowl_placed" | "heartbeat",
  "amount_ml": number (change, drink/refill only),
  "bowl_ml": number (current scale reading, sent on EVERY event),
  "timestamp": UTC epoch seconds,
  "dog": "jojo" | "billie" | "unknown" (drinks only; null otherwise),
  "unknown_reason": "both_tags" | "no_tag" (unknown drinks only) }
```

## Field rules

- `bowl_ml` is on every event.
- `amount_ml` is only on drink and refill events. It is the size of the change in ml.
- `dog` is null on every event except drinks.
- `unknown_reason` is only on drinks where `dog` is `"unknown"`.
- `timestamp` is in UTC epoch seconds.

## Examples

Refill:

```json
{ "type": "refill", "amount_ml": 1200, "bowl_ml": 1500, "timestamp": 1797404400, "dog": null }
```

Drink (known dog):

```json
{ "type": "drink", "amount_ml": 85, "bowl_ml": 1415, "timestamp": 1797406920, "dog": "jojo" }
```

Drink (unknown dog):

```json
{ "type": "drink", "amount_ml": 40, "bowl_ml": 1375, "timestamp": 1797412500, "dog": "unknown", "unknown_reason": "no_tag" }
```

Heartbeat:

```json
{ "type": "heartbeat", "bowl_ml": 1375, "timestamp": 1797413400, "dog": null }
```

Bowl removed:

```json
{ "type": "bowl_removed", "bowl_ml": 0, "timestamp": 1797415500, "dog": null }
```

Bowl placed:

```json
{ "type": "bowl_placed", "bowl_ml": 1370, "timestamp": 1797415620, "dog": null }
```
