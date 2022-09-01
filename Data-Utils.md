## `Composite(Async)DataProcessor<T, I, D>`
Implements an `I(Async)DataProcessor<T, I, D> which combines a list of other data processors by invoking them in a row and chaining their results. Processors can be added using `AddProcessor`, and are invoked in increasing value of their `order` parameter.

## `Delegate(Async)DataProcessor<T, I, D>`
Implements an `I(Async)DataProcessor<T, I, D>` which simply invokes a set of delegates it's given. Does nothing if `null` is used instead of a delegate.

## `ConstantDataProcessor<T, I, D>`
Implements an `IDataProcessor<T, I, D>` which replaces any data with a constant value. Optionally disposes the old data if it implements `IDisposable`.

## `(Async)DataProcessorFilter<T, I, D>`
Implements an `I(Async)DataProcessor<T, I, D>` which proxies to another processor if a given filter function returns `true`, otherwise does nothing. Can be used to filter out what targets a processor should affect.

## `AsyncProcessorWrapper<T, I, D>`
Implements an `IAsyncDataProcessor<T, I, D>` which wraps a synchronous `IDataProcessor<T, I, D>`

## `ScopedObjectRegistrar<T>`
A singleton which implements an `IScopeRegistrar<T>` which calls `IScopedObject.RegisterScopes` if the target implements this interface.

## `DataScopeMultiplexer<T>`
