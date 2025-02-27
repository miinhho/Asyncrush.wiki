## Retrying

To use retry feature, just write options!

```typescript 
stream.use(
  [(v: number) => v + 1, (v: number) => v + 3],
  { retries: 2, retryDelay: 10, maxRetryDelay: 100, 
    jitter: 0.1, delayFn: (attempt, baseDelay) => baseDelay * Math.pow(2, attempt),
  });
```

**Retry Options**
- `retries`
  - set the retry count
- `retryDelay`
  - set the retry delay
  - if `jitter` is bigger then 0, `retryDelay` option become base delay effected by `jitter`
- `maxRetryDelay`
  - set the max retry delay
  - required when `jitter` is bigger then 0
- `jitter`
  - set the jitter which make random delay
  - If random delay is bigger then `maxRetryDelay`, delay value will be `maxRetryDelay`

>[!Tip]
> **Jitter formula**  
> $0 < x < 1$ (`Math.random`)  
> $delay = delay * (1 + jitter * (x * 2 - 1))$  