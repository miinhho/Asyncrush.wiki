# Types

## RushOptions
Constructor options for `RushStream` & `RushSubscriber`.  

```typescript
{
  /** Whether continue on error */
  continueOnError?: boolean;

  /** Debugging hooks */
  debugHook?: RushDebugHook<T>;

  /** Configuration for backpressure support */
  backpressure?: Partial<BackpressureOptions>;

  /** EventTargets or EventEmitters that should be tracked for cleanup */
  eventTargets?: Array<EventTarget | { on: Function; off: Function }>;
};
```

<br>

## RushObserveStream
Partial type for observer's stream options.  

```typescript
{
  /** Emits the next value */
  readonly next?: (value: T) => void;

  /** Emits an error */
  readonly error?: (err: unknown) => void;

  /** Emits the completion event */
  readonly complete?: () => void;
}
```

<br>

## RushUseOption
Options for applying middlewares.  

```typescript
{
  /** Retries while error resolved */
  readonly retries?: number;

  /** Retry delay */
  readonly retryDelay?: number;

  /** Max retry delay */
  readonly maxRetryDelay?: number;

  /** Jitter for randomizing retry delay time */
  readonly jitter?: number;

  /** Function for setting delay time by attempt */
  readonly delayFn?: (attempt: number, baseDelay: number) => number;

  /** Error handler */
  readonly errorHandler?: (error: unknown) => void;
}
```

<br>

## RushMiddleware
Middleware function type.  

```typescript
(value: I) => O | Promise<O>;
```

<br>

## RushDebugHook
Options for debugging lifecycle and event processing.  

```typescript
{
  /**
   * Called when a value is emitted to the stream middlewares
   * @param value - The value being emitted
   */
  onEmit?: (value: T) => void;

  /**
   * Called when a subscriber is added to the stream
   * @param subscriber - The subscriber that was added
   */
  onSubscribe?: (subscriber: RushSubscriber<T>) => void;

  /**
   * Called when a subscriber is removed from the stream
   * @param subscriber - The subscriber that was removed
   */
  onUnsubscribe?: (subscriber: RushSubscriber<T>) => void;

  /**
   * Called when a new listener is attached to the stream
   * @param observer - The listener that was attached
   */
  onListen?: (observer: RushObserveStream<T>) => void;

  /**
   * Called when the stream is stopped
   * @param option - whether the stream was destroyed or completed
   */
  onUnlisten?: (option?: 'destroy' | 'complete') => void;

  /**
   * Called when an error occurs in the stream
   * @param error - The error that occurred
   */
  onError?: (error: unknown) => void;
}
```

<br>

## BackpressureMode
Backpressure mode options to control flow.  

```typescript
{
  /** Drop events when buffer is full */
  DROP = 'drop',

  /** Notify producer to pause when buffer reaches high watermark */
  NOTIFY = 'notify',

  /** Wait for buffer space by returning a Promise */
  WAIT = 'wait',
}
```

<br>

## BackpressureOptions
Configuration options for backpressure.  

```typescript
{
  /** Maximum buffer size */
  highWatermark: number;

  /** Buffer level at which to resume normal flow */
  lowWatermark: number;

  /** How to handle backpressure when buffer is full */
  mode: BackpressureMode;

  /** Timeout in ms for wait mode (prevents infinite blocking) */
  waitTimeout?: number;
}
```

<br>

## BackpressureResult
Result of a backpressure operation.  

```typescript
{
  /** Whether the value was accepted */
  accepted: boolean;

  /** The value, if it was accepted */
  value?: T;

  /** Promise to wait on if in WAIT mode */
  waitPromise?: Promise<void>;
}
```
