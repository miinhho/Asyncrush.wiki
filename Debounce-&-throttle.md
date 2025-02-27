## Debounce

To debounce the stream, use `debounce` method  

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

This example debounces the stream by 100 ms  
`debounce` method can be used anywhere in stream, front of `listen`, or back of `listen`....  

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

This example throttles the stream by 100 ms  
`throttle` method can be used anywhere in stream, like `debounce`!