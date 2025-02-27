## Buffer

To use buffer, use `maxBufferSize` option in `RushStream`  

```typescript
const stream = new RushStream<number>(
  observer => {
    observer.next(1);
    observer.next(2);
  },
  { maxBufferSize: 2 }
);
```

If `maxBufferSize` is set, stream will store values in buffer if it paused  
If it is difficult to choose the buffer size, I recommend 1000  

When buffer size exceeds `maxBufferSize`, oldest value will be removed and new value will be stored  