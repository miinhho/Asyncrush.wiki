## Make a middleware

To make middleware, you need just simple function!  

```typescript
const myMiddleware: RushMiddleware = (v: number) => v + 1;
```

`RushMiddleware` type declaration is not required,  
But I **recommend declaring type by `RushMiddleware`**  
to clearly mark this function is for middleware  

<br>

## Register middleware to stream

To register middleware, use `use` method in `RushStream`  

```typescript
stream.use(
  (v: number) => v + 1,
  async (v: number) => `${v} processed`
);
```

Middlewares execute top to bottom  
Data finally handled by in `listen` on stream  

> [!Caution]
> **`use` method must be in front of `listen` method!**

<br>

> [!Important]
> **Asyncrush not support multiple use**
> If you want different middleware stream, just create another stream!
>
> (I created a feature that could use multiple uses, but it resulted in a serious decrease in performance)

<br>

## Error handling from `use`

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
  - called when error occured in middleware stream
  - `(err) => void`
- continueOnError (default: true)
  - if it is true, error handler in `listen` called
  - if it is false, error handler in `listen` is not called

