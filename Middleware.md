## Creating Middleware

To create a middleware, simply define a function!

```typescript
const myMiddleware: RushMiddleware = (v: number) => v + 1;
```

Although the `RushMiddleware` type declaration is not required,  
It is recommended to declare the type as `RushMiddleware` to clearly indicate that the function is intended for middleware use.  

<br>

## Registering Middleware

To register a middleware, use the `use` method in `RushStream`  

```typescript
stream.use(
  (v: number) => v + 1,
  async (v: number) => `${v} processed`
);
```

Middlewares execute in a **top-to-bottom** order.  
The data is eventually handled in the listen method of the stream.  

> [!Caution]
> The `use` method must be called **before** the `listen` method!

<br>

## Middleware Limitations

Asyncrush does not support multiple use calls for the same stream. If you need different middleware pipelines, simply create a new stream.  

_(A feature allowing multiple use calls was implemented, but it caused a significant performance degradation.)_  

<br>

## Error handling in Middleware

Middleware is simply a function, so you can handle errors directly within each middleware.  

However, you can also register a global error handler using the `use` method to control the behavior when an error occurs.  
This allows you to specify whether the stream should terminate when an error is encountered.  

```typescript
stream.use(
  [(v: number) => v + 1, async (v: number) => `${v} processed`],
  { 
    errorHandler: (err) => console.error(err),
    continueOnError: true
  }
)
```


### Error handling Options

To use options in the use method, you should pass the middlewares inside an array.  

- `errorHandler`
  - A function called when an error occurs in the middleware stream.  
  - `(err) => void`  
- `continueOnError` (default: `true`)
  - if `true`, the error handler in `listen`will be triggered.  
  - if `false`, the error handler in `listen` will not be triggered.  

