As you'd expect, array assertions deal with the elements in an array. Compare this with [property] and [simple] assertions, which deal with entity properties and whole entities, respectively.

## hasElements

Verifies that the contextual value (an array) contains the given elements.

```typescript
Assert(results).hasElements([4,5,6]);
```