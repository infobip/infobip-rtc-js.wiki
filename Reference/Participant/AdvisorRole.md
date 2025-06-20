# `extends` [`Role`](./Role)

- [`constructor(advise: string[])`](#constructor)

\
\
<a name="constructor"></a>

## `constructor(advise)`

### Description

Creates a new instance of `AdvisorRole`.

### Arguments

- `advise`: [`string[]`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - 
Array of call IDs advised by this participant.

### Example

```javascript
let advisorRole = new AdvisorRole(["sample-call-id"]);
console.log(`Role type is: ${advisorRole.type}, this participant is advising: ${advisorRole.advise}`);
```
