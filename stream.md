### Make a stream

To create a stream, create new `EmitStream`  

`EmitStream` requires callback function that returns clear function  
called when stream is completed  

You can get or generate data with observer in callback  

```typescript
const stream = new EmitStream<number>((observer) => {
  let i = 0;
  const id = setInterval(() => observer.next(i++), 100);
  return () => clearInterval(id);
});
```

<br>

### Subscribe stream

To subscribe a stream, use `listen` method  

```typescript
stream.listen({
  next: (v: any) => console.log(v),
  error: (e) => console.error(e),
  complete: () => console.log('Completed!),
});
```

**`listen` method parameter**
- `next` (optional)
  - function that called when data gets out of stream
  - `(value) => void`
- `error` (optional)
  - function that called when error occured from stream
  - `(error) => void`
- `complete` (optional)
  - function that called when stream completed
  - `() => void`

<br>

### Unsubscribe stream

To unsubscribe stream, use `unlisten` method  

```typescript
stream.unlisten();
```

**`unlisten` method option**
- 'destroy'
  - clear all handlers in stream
- 'complete' (default)
  - clear all handlers & emit complete event in stream

**`unlisten` method clear all handlers!**

<br>

### Pause & resume the stream

To pause the stream, use `pause` method  

```typescript
stream.pause();
```

It pause **event handler**. not the data flow  
Stream uses buffer by default. so data is stored in buffer although stream is paused  

<br>

To resume the stream, use `resume` method  

```typescript
stream.resume();
```

It resume **event handler**. not the data flow  
If data was stored in buffer, it handled when stream resumed  

Currently, buffer being handled with no delay  
I planned to add delay option  

