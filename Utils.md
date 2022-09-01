Procedurline has some utility classes and functionality whose purpose is to make the code more clean and easier to write. Most of these are in the `Misc` code folder.

## `VoidBox`
An empty struct with equality operators which always return false. Used to NOP out generic type arguments.

## `DisposablePool`
Keeps track of a list of `IDisposable`s, which can then be disposed all at once. Disposables are disposed in the reverse order of their addition.

`DisposablePoolComponent` is a Monocle component which can be used to create a `DisposablePool` with the lifetime of a Monocle entity. It is disposed once the entity or component is removed, or when the scene ends.

## `AsyncRef<T>`
A helper class which can be used to pass objects by reference when calling asynchronous methods.

## `AsyncUtils`
Provides helper methods which make dealing with async methods easier:
- `.ContinueWithOrInvoke`: adds a continuation handler to a task, but also immediately invokes the handler if the task already finished. Makes sure the handler is only called once
- `.OrCancelled`: creates a new task which finishes either when the original task finishes, or when the given `CancellationToken` gets cancelled. This can be used to abort awaiting of a given long-running task.
- `.WrapResult`: returns a new task which returns the result of the original task after applying a wrapper function.
- `.WrapAsync`: returns an `IAsyncDataProcessor<T, I, D>` which wraps a synchronous `IDataProcessor<T, I, D>`. This creates an instance of [`AsyncProcessorWrapper<T, I, D>`](Data-Utils#asyncprocessorwrappert-i-d)

## GlobalManager
A `GameComponent` which deals with miscellaneous tasks, like invalidating the default scopes. It can be accessed using `ProcedurlineModule.GlobalManager`