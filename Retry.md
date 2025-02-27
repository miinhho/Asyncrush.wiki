## Retrying

To use the retry feature, simply provide the options!

```typescript 
stream.use(
  [(v: number) => v + 1, (v: number) => v + 3],
  { retries: 2, retryDelay: 10, maxRetryDelay: 100, 
    jitter: 0.1, delayFn: (attempt, baseDelay) => baseDelay * Math.pow(2, attempt),
  });
```

**Retry Options**
- `retries`  
  - Sets the number of retry attempts.  
- `retryDelay`  
  - Sets the delay between retries.  
  - If `jitter` is greater than 0, the `retryDelay` becomes the base delay, and it will be affected by the `jitter`.  
- `maxRetryDelay`  
  - Sets the maximum retry delay.  
  - This is required when `jitter` is greater than 0.  
- `jitter`
  - Sets the `jitter`, which introduces random delay.  
  - If the random delay exceeds the `maxRetryDelay`, the delay will be capped at `maxRetryDelay`.  

>[!Tip]
> **Jitter formula**  
> $0 < x < 1$ (`Math.random`)  
> $delay = delay * (1 + jitter * (x * 2 - 1))$  