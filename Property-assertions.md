The following methods analyze the components of an entity, rather than the [entity as a whole][entity]. As with entity assertions, property assertions can be negated with `not` and `maybe` (see [core selectors and modifiers][core]).

## has
A shorthand alias for [hasProperties](#hasProperties), [hasProperty](#hasProperty), and [hasKeys](#hasKeys).

```
  Assert([1,2,3]).has([1,2]);               // same as .hasKeys([1,2])
  Assert({ myProp: 3 }).has("myProp");      // same as .hasProperty(o => o.myProp)
  Assert({ myProp: 3 }).has(o => o.myProp); // same as .hasProperty(o => o.myProp)
  Assert({ myProp: 3 }).has({ myProp: 3 }); // same as .hasProperties({ myProp: 3 })
```

## hasAll
Shorthand for [hasAllProperties](#hasAllProperties).

## hasProperties
Recursively asserts over the contextual value's properties.

The following example demonstrates several ways of making these assertions.

```typescript
  Assert(viewModel).hasProperties({
    username: /exampleuser\d+/,
    email: e => Assert(e).matches(/\w+\@example.com/),
    academicInfo: {
      gpa: g => g > 3.5,
      type: "Graduate Student"
    }
  });
```

Each property can be a:

1. lambda returning a boolean pass/fail
2. void lambda
3. lambda using a complete fluent sentence (as opposed to one with dangling core functions)
4. regular expression
5. value whose type is the same as the original property. In this case, a strict equals (===) will be performed.
6. nested dictionary of property assertions for that (complex) value's properties

## hasAllProperties

Like `hasProperties`, except that it requires (at compile time) all properties to be specified, not only a subset. Failure to do so will result in compile-time errors. This helps ensure that your tests stay up-to-date with any model changes.

## hasKeys

Verifies that the contextual value contains the given keys, with no assumptions made about the corresponding values.

```typescript
Assert(viewModel).hasKeys(["one", "two", "three"]);
```

## hasElements

Verifies that the contextual value (an array) contains the given elements.

```typescript
Assert(results).hasElements([4,5,6]);
```

[entity]: entity-assertions "Entity assertions wiki page"
[core]: core-selectors-and-modifiers "Core selectors and modifiers wiki page"