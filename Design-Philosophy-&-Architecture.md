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
Asyncrush is split into two main components: `RushStream` and `RushObserver`.  

### `RushStream`
The heart of the library, `RushStream` manages the lifecycle of a stream, from event production to consumption. Its architecture is designed as a pipeline:

**Producer**: A user-defined function that feeds events into the source observer.  
**Source Observer**: Captures raw events from the producer.  
**Middleware Layer**: Transforms events via the `use` method, with optional retry logic and error handling.  
**Output Observer**: Distributes processed events to listeners and subscribers.  
**Subscribers**: Supports multicast by broadcasting events to multiple `RushObserver` instances.

<br>

**Key mechanisms**:

1. **Backpressure**: When paused, events are buffered (with a configurable `maxBufferSize`) and flushed upon resume.  
2. **Event Control**: Debounce and throttle options regulate event frequency.  
3. **Lifecycle Management**: Methods like `listen`, `unlisten`, `pause`, and `resume` provide full control over the stream.  

<br>

### `RushObserver`
A lightweight observer implementation that follows the traditional Observer pattern with a twist:  

1. **Chained Handlers**: Supports multiple listeners for `next`, `error`, and `complete` events by chaining callbacks.  
2. **Error Continuation**: Optional `continueOnError` flag allows the observer to persist through errors.  
3. **Clean Disposal**: `destroy` and `complete` methods ensure proper resource cleanup.  

The `RushObserver` acts as both a standalone utility and an integral part of `RushStream`, enabling flexible event handling.