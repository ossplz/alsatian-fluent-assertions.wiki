The fluent assertions API has several operators available to modify the current, fluent expression.
They are listed alphabetically, below.

## lastContextualValue

Unwraps the contextual value from the Expect framework, and returns it. Useful mainly for debugging.

```typescript
let propVal = Assert({ prop: 3 }).has(p => p.prop).lastContextualValue;
// propVal now equals 3
```

## maybe

Facilitates parameterized testing (e.g., `@TestCase`).

```typescript
Assert(lambda)
  .maybe(ok)
  .to.throw();
```

## not

Negates subsequent context, e.g., `Assert(val).not.equals(3)`.

**Note:** Negation only applies to the next term. For example:

```typescript
Assert(lambda)
  .not.throws(MyError)
  .that.has({ message: msg });
```

It might be tempting to believe this assertion will pass as long as any errors thrown don't have a message
equal to `msg`. However, `.not.throws()` will fail before `.has()` has a chance to execute. The proper
way to write this is:

```typescript
Assert(lambda)
  .throws(MyError)
  .not.has({ message: msg });
```

## that

Narrows the assertion scope to the last operation's implied result. Available only when
narrowing the scope is possible/meaningful.

```typescript
Assert({ prop: 3})
  .has(p => p.prop)
  .that.equals(3);   // valid assertion.
Assert({ prop: 3})
  .has(p => p.prop)
  .equals(3);        // will fail - speaks of original object, which does not equal 3.
```