## Make a stream

To create a stream, create new `RushStream`.  

`RushStream` requires a callback function that returns clear function.  
which is called when stream is completed.  

You can retrieve or generate data using the observer within the callback.  

```typescript
const stream = new RushStream<number>((observer) => {
  let i = 0;
  const id = setInterval(
    () => observer.next(i++), 100
  );

  return () => clearInterval(id);
});
```

<br>

## Subscribe stream

To subscribe a stream, use `listen` method in `RushStream`.  

```typescript
stream.listen({
  next: (v) => console.log(v),
  error: (e) => console.error(e),
  complete: () => console.log('Completed!),
});
```

**`listen` method parameter**
- `next` _(optional)_
  - A function that is called when data is emitted from the stream.  
  - `(value) => void`
- `error` _(optional)_
  - A function that is called when an error occurs in the stream.  
  - `(error) => void`
- `complete` _(optional)_
  - A function that is called when the stream is completed.  
  - `() => void`

<br>

## Unsubscribe stream

To unsubscribe the stream, use the `unlisten` method in `RushStream`.  

```typescript
stream.unlisten();
```

**`unlisten` method option**
- `destroy`
  - Destroys the observers, clears all handlers, buffers, and options in the stream
- `complete` _(default)_
  - Completes the observers in the stream


<br>

## Pause & resume the stream

To pause the stream, use `pause` method in `RushStream`.  

```typescript
stream.pause();
```

It pauses the **event handler**. not the data flow.  
If the stream uses a buffer, data is stored in the buffer even when the stream is paused.  

<br>

To resume the stream, use `resume` method in `RushStream`.  

```typescript
stream.resume();
```

It resume the **event handler**. not the data flow.  
If data was stored in the buffer, it will be handled when the stream resumes.  


