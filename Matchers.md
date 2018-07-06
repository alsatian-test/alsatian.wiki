Now you've set up some tests, it's time to check your code is working. Let's start easy.

## toBe

To be or not to be, that is the question! Simply put this checks whether actual === expected

```typescript
Expect(1 + 1).toBe(2);
Expect(1 + 1).not.toBe(3);
```

## toEqual

Next we can check if it's pretty much the same actual == expected

```typescript
Expect("1").toEqual(1);
Expect(1 + 1).not.toEqual("3");
```

## toMatch

Now a cheeky little regular expression if you don't mind

```typescript
Expect("something").toMatch(/some/);
Expect("another thing").not.toMatch(/something/);
```

## toBeDefined

Is it there or not? actual !== undefined

```typescript
Expect("something").toBeDefined();
Expect(undefined).not.toBeDefined();
```

## toBeNull

Is it something or not? actual === null

```typescript
Expect(null).toBeNull();
Expect("something").not.toBeNull();
```

## toBeTruthy

Is it trueish? actual == trueish

```typescript
Expect(1).toBeTruthy();
Expect(0).not.toBeTruthy();
```

## toContain

Does the string contain another string or an array contain an item?

```typescript
Expect("something").toContain("thing");
Expect([1, 2, 3]).toContain(2);
Expect("another thing").not.toContain("something");
Expect([1, 2, 3]).not.toContain(4);
```

## toBeEmpty

Is an array, string or object empty?

```typescript
Expect([]).toBeEmpty();
Expect("").toBeEmpty();
Expect({}).toBeEmpty();
Expect([ "some", "items" ]).not.toBeEmpty();
Expect("something").not.toBeEmpty();
Expect({ a: "property" }).not.toBeEmpty();
```

## toBeGreaterThan

Which one's larger (hopefully the actual)

```typescript
Expect(2).toBeGreaterThan(1);
Expect(1).not.toBeGreaterThan(2);
```

## toBeLessThan

For when you don't want things to get out of control, check it's not too big

```typescript
Expect(1).toBeLessThan(2);
Expect(2).not.toBeLessThan(1);
```

## toThrow

Check whether a function throws an error

```typescript
Expect(funct).toThrow();
Expect(func).not.toThrow();

// note async checks must be awaited
await Expect(asyncFunc).toThrowAsync();
await Expect(asyncFunc).not.toThrowAsync();
```

## toThrowError

Check whether a function throws a specific error with a given message

```typescript
Expect(func).toThrowError(TypeError, "things went wrong");
Expect(func).not.toThrowError(TypeError, "super nasty error");

// note async checks must be awaited
await Expect(asyncFunc).toThrowErrorAsync(TypeError, "things went wrong");
await Expect(asyncFunc).not.toThrowErrorAsync(TypeError, "super nasty error");
```