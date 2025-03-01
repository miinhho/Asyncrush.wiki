## Design Philosophy
The architecture of Asyncrush is built on three core principles:

1. **Simplicity & Flexibility**:  
The API is straightforward, allowing developers to quickly integrate it into their projects while offering advanced customization via middleware and options.  
> Example: The `use` method supports both simple middleware chaining and complex retry configurations.  

2. **Performance & Control**:  
By separating the source observer (producer) and output observer (consumer), Asyncrush ensures efficient event distribution with minimal overhead.  

> Features like buffering, debounce, and throttle give developers fine-grained control over event flow.  

3. **Reliability**:  
Built-in error handling, retry logic, and continuation options make it suitable for production-grade applications where resilience is critical.

<br>

## Architecture
[About Middleware Stream Architecture](https://dev.to/miinhho/middleware-stream-architecture-with-asyncrush-4hja)  
[Difference of Middleware Stream & Traditional Stream ](https://dev.to/miinhho/middleware-stream-architecture-how-it-breaks-away-from-traditional-streams-1dnj)