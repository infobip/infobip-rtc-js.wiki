```
type ConfidenceRating = { [key: string]: number }
```

Defined as a map in which the keys are detection class names of type
[`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) and values are
confidence scores of type
[`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number).

Detection classes include: `HUMAN`, `MACHINE`, `NOISE`, `SILENCE`, `RINGING`, `MUSIC`, and `OTHER`.

### Example

```javascript
let confidenceRating: ConfidenceRating = {
    'HUMAN': 0.85,
    'MACHINE': 0.05,
    'NOISE': 0.03,
    'SILENCE': 0.02,
    'RINGING': 0.02,
    'MUSIC': 0.02,
    'OTHER': 0.01
}
```
