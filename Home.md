The fluent assertions plugin for the Alsatian xUnit framework provides a way to string assertions
together with the possibility of narrowing the assertion scope, allowing you to communicate test
assertions clearly and concisely. **The default API in Alsatian begins with `Expect`, but this library
uses `Assert`, instead, in order to avoid confusion.**

To help you choose which API you want to use, please take a look at the examples on this page.

Here an example of some fluent assertions that narrow the scope, as they go:

```typescript
Assert(viewModel)
  .is(SomeClass)
  .has(o => o.prop)
  .that.hasMatch(/(\d+)/) // narrow scope (that) to prop, then match
  .that.has(matchParts => +matchParts[0])
  .that.equals(3);
```

Here's what that would look like in Alsatian's default Expect API:

```typescript
Expect(viewModel instanceof SomeClass).toBeTruthy();
Expect(viewModel.prop).toBeDefined();
let regex = /(\d+)/;
Expect(viewModel.prop).toMatch(regex);
Expect(viewModel.prop.match(regex)[0]).toEqual(3);
```

Which API you use may depend on what you're trying to accomplish. If you have
the fluent assertions plugin installed with Alsatian, you can use both, as you see fit.

Finally, it's worth noting that the first example can be written another way:

```typescript
Assert(viewModel)
  .is(SomeClass)
  .has({
    prop: p => Assert(p)
      .hasMatch(/(\d+)/)
      .that.hasElements([d => +d == 3], "fromStart");
  });
```

## Forking scopes

Note that, at the fluent level, scopes can only narrow. To fork a scope, there are at least a
couple options. First, you can break it apart by assigning it to a variable:

```typescript
let a = Assert(viewModel).has(v => v.someProp);
a.that.has(p => p.itsOwnProp);
a.that.has(p => p.someOther).that.equals(3);
```

Or, you can use [properties matchers][properties]:

```typescript
Assert(viewModel)
  .has({
    someProp: p => Assert(p).defined(),
    someOther: 3,
  });
```

[properties]: property-assertions "Property assertions page"