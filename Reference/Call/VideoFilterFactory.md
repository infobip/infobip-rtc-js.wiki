<a name="video-filter-factory"></a>

## `type VideoFilterFactory = () => VideoFilter`

### Description

Creator function which, when called, returns a new object instance implementing the [`VideoFilter`](./VideoFilter)
interface.

### Arguments

- `none`

### Returns

- [`VideoFilter`](./VideoFilter) - Instance of `VideoFilter` interface.

### Example

```javascript
let videoFilterFactory = () => createVideoFilterImplementation();
let videoFilter = videoFilterFactory();
```