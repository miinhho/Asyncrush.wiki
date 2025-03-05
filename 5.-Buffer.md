## Buffer

To use a buffer, use the `maxBufferSize` option in `RushStream`.    

```typescript
const stream = new RushStream<number>(
  observer => {
    observer.next(1);
    observer.next(2);
  },
  { maxBufferSize: 2 }
);
```

If `maxBufferSize` is set, the stream will store values in the buffer when paused.  
If you're unsure about the buffer size, a value of 1000 is recommended.  

When the buffer exceeds the `maxBufferSize`, the oldest value will be removed to make room for the new value.  