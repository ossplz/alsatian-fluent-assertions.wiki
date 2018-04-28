The following assertions deal with the components of an entity. As with [simple] and [array] assertions, property assertions can be negated with `not` and `maybe` (see [operators]).

## has
A shorthand alias for [hasProperties](#hasProperties), [hasProperty](#hasProperty), 
[hasElements](array-assertions#hasElements), and [hasKeys](#hasKeys).

```
  Assert(["a","b","c"]).has(2);             // same as .hasKeys([2])
  Assert(["a","b","c"]).has(["b","c"]);     // same as .hasElements(["b","c"])
  Assert({ myProp: 3 }).has("myProp");      // same as .hasProperty(o => o.myProp)
  Assert({ myProp: 3 }).has(o => o.myProp); // same as .hasProperty(o => o.myProp)
  Assert({ myProp: 3 }).has({ myProp: 3 }); // same as .hasProperties({ myProp: 3 })
```

## hasAll
Alternative [hasProperties](#hasProperties) that requires (at compile time) **all properties** to be specified, not only a subset. Failure to do so will result in compile-time errors. This helps ensure that your tests stay up-to-date with any model changes.

## hasAllAsserts
As with [hasAll](#hasAll) and [hasProperties](#hasProperties), this is an alternative to [hasAsserts](#hasAsserts) that requires (at compile time) **all properties** to be specified, not only a subset.

## hasAsserts
Alias for either [hasElements](array-assertions#hasElements) or [has](#has)/[hasProperties](#hasProperties)
called with `MatchMode.asserts`. When calling user-provided lambdas, this ensures the contextual
value is already wrapped in an `Assert()`.

```typescript
Assert(myArray).hasAsserts([v => v.matches(/something/)]);
Assert(obj).hasAsserts({ myProp: v => v.equals(2) });
Assert(myArray).hasElements([v => v.matches(/something/)], MatchMode.asserts);
Assert(obj).hasProperties({ myProp: v => v.equals(2) }, MatchMode.asserts);
```

As with the aliased methods, this only impacts lambda assertion behavior. All other behavior, like non-lambda-valued property/element comparisons, remains the same.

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

## hasKeys

Verifies that the contextual value contains the given keys, with no assumptions made about the corresponding values.

```typescript
Assert(viewModel).hasKeys(["one", "two", "three"]);
```

[simple]: simple-assertions "Simple assertions wiki page"
[array]: array-assertions "Array assertions wiki page"
[core]: core-selectors-and-modifiers "Core selectors and modifiers wiki page"