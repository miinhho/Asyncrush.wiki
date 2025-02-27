## Debounce

To debounce the stream, use the `debounce` method in `RushStream`.  

```typescript
const stream = new RushStream<number>(
  observer => {
    setTimeout(() => observer.next(1), 0);
    setTimeout(() => observer.next(2), 80);
    setTimeout(() => observer.next(3), 200);
  }
);

stream.debounce(100).listen({
  next: (value) => {
    console.log(value);
  },
    complete: () => {
  },
});
```

This example debounces the stream for 100 ms.    
The `debounce` method can be used any point in the stream.  

<br>

## Throttle

To throttle the stream, use `throttle` method  

```typescript
const stream = new RushStream<number>(
  observer => {
    setTimeout(() => observer.next(1), 0);
    setTimeout(() => observer.next(2), 80);
    setTimeout(() => observer.next(3), 200);
  }
);

stream.throttle(100).listen({
  next: (value) => {
    console.log(value);
  },
    complete: () => {
  },
});
```

This example throttles the stream for 100 ms.    
The `throttle` method can be used any point in the stream.  