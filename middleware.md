### Make a middleware

To make middleware, just simple function is needed!  

```typescript
const mw: EmitMiddleware = (v: number) => v + 1;
```

`EmitMiddleware` type declaration is not required,  
But I **recommend declaring `EmitMiddleware`**  
to clearly distinguish this function is for middleware  

<br>

### Register middleware to stream

To register middleware, use `use` method in `EmitStream`  

```typescript
stream.use(
  (v: number) => v + 1,
  async (v: number) => `${v} processed`
);
```

Middlewares execute top to bottom  
Data finally handled by stream listener  

<br>

### Error handling from `use`

You can register error handler to `use` method  
And control whether when error occured, stream should end  

```typescript
stream.use(
  [(v: number) => v + 1, async (v: number) => `${v} processed`],
  { 
    errorHandler: (err) => console.error(err),
    continueOnError: true
  }
)
```

You should put middlewares in array to use options in `use` method  

**Error handling Options**
- errorHandler
  - called when error occured
  - `(err) => void`
- continueOnError (default: true)
  - if it is true, stream is destroyed
  - if it is false, stream is not destoryed

