## The fluent grammar can be weird sometimes, yes?

Yes, but we're coding, not writing prose. 😛 We're doing our best within the confines of English and Typescript. So, please... file your formal complaints with Microsoft and Britain, and definitely Microsoft's British headquarters.

Example:
```typescript
Assert(something).not.is(Mine);
Assert(val)
  .has(v => v.prop)
  .that.not.equals(3);
```

Moral of the story: if the API allows you to type it, it should work, even if the grammar sounds a bit off.
If it doesn't work, then we might have a real issue. In that case, please let us know by submitting an issue.

## Where is feature X? Would you please add fluent operator Y?

The API is still in an early stage of development, so we might come to it on our own, soon.

In the near future, we hope to add several more fluent methods, and maybe to support Alsatian xUnit's Spy functionality.

