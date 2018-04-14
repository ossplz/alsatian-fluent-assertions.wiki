Where [property assertions][props] deal with an entity's specific properties, simple entity assertions talk about the whole entity, itself. This page describes the available methods.

## equals

Compares the contextual value with an expected one. By default, the comparison is shallow and strictly equal (===).

**Scope:** Preserves/unchanged.

```typescript
equals(expected: T, eqType: EqType = EqType.strictly): IFluentCore<T>;
```

### Example

```typescript
Assert(returnVal).equals(3.14);
Assert(viewModel).has(p => p.prop).that.equals(3.14);
```

A number of helper methods exist mainly for readability:

```typescript
strictlyEquals(expected: T): IFluentCore<T>;
looselyEquals(expected: T): IFluentCore<T>;
deeplyEquals(
        expected: T,
        eqType: EqType.strictly | EqType.loosely = EqType.strictly
    ): IFluentCore<T>;
deepStrictlyEquals(expected: T): IFluentCore<T>;
deepLooselyEquals(expected: T): IFluentCore<T>;
```
### Comparison types

EqType can be one of `deepStrictly`, `deepLoosely`, `loosely`, or `strictly`.

## defined

Checks whether the contextual value is defined.

**Scope:** Preserves/unchanged.

```typescript
defined(): FluentMatcherCore<T, TParent>;
```

### Example

```typescript
Assert(val).defined();
```

## matches, hasMatch

Check whether the contextual value matches the given regular expression.

**Scope:** `hasMatch` optionally narrows the scope (see [that]) to the matching parts. Exists to avoid
grammar-related confusion.

```typescript
matches(matcher: RegExp): IFluentCore<string>;
hasMatch(matcher: RegExp): INarrowableFluentCore<T, Array<string>>;
```

### Example

```typescript
Assert(val)
  .matches(/(\d+)-(\d+)-(\d+)/);

// or

Assert(val)
  .hasMatch(/(\d+)-(\d+)/)
  .that.has(parts => +parts[1])
  .that.equals(3);
```

## throws

Checks whether the contextual value throws an error. The parameter `errorType` is optional,
and, if provided, the assertion will fail if the thrown error isn't an instance of it.

**Scope:** Can be narrowed to the actual error object for further matching (see [that]).

```typescript
throw(): INarrowableFluentCore<T, Error>;
throw<TError extends Error>(errorType?: {
        new(...args: Array<any>): TError;
    }): INarrowableFluentCore<T, TError>;
```

### Example

```typescript
Assert(lambda)
  .throws(MyError)
  .that.has({
    message: /some regex/,
    custom: c => Assert(c).defined() // ...
  });
```

## satisfies

Checks whether the contextual value satisfies the given predicate (causes it to evaluate to true).

**Scope:** Preserves/unchanged.

```typescript
satisfies(
        predicate: (t: T) => boolean
    ): IFluentCore<T>;
```

### Example

```typescript
Assert(val).satisfies(v => complicatedBizConstraint(val));
```

## is

Checks whether the contextual value is an instance of the expected type.

**Scope:** Preserves/unchanged.

```typescript
is(expectedType: {
        new(): any;
    }): IFluentCore<T>;
```

### Example

```typescript
Assert(val).is(MyModel);
```

## has

Existence-checks the selected property and optionally narrows the fluent context to its value.

**Scope:** Can be narrowed to the selected property's value (see [that]).

```typescript
has<R>(selector: (t: T) => R): INarrowableFluentCore<T, R>;
```

### Example

```typescript
Assert(myModel).has(p => p.prop).that.equals(42);
```

[props]: property-assertions "Property assertions wiki page"
[that]: operators#that "The 'that' scope operator documentation."