One of the biggest design challenges which Procedurline's (re-)design had to tackle was caching. To be more precise, this is referring to the following aspects:
- **cache keying**: when cached data can be utilized instead of having to execute the expensive operation which is cached
- **cache invalidation**: when cached data should be discarded from the cache, as e.g. the original data might have changed

Procedurline tackles both of these challenges using its *data scoping system*, consisting of *data scopes* (represented using the `DataScope` class in code) and *data scope keys* (`DataScopeKey`). A data scope is an named or anonymous abstract collection of "things" something can belong to. For example, there is a scope all player-related things belong to (`$PLAYER`), one all sprites belong to (`$SPRITE`), and a global scope everything belongs to (`$GLOBAL`). "Things" belong to a respective subset of all scopes, which are represented by them being "registered" on data scope key instances.

## Data Scopes
**TODO**

## Data Scope Keys
Data scope key instances encapsulate a collection of unique data scopes they are registered on, they are considered *equivalent* if they are registered on the exact same set of scopes. On a more implementation-focused level, scope keys also implement helper methods to e.g. copy a scope key's state onto another instance (`DataScopeKey.Copy()`), clone a scope key to create a new instance (`DataScopeKey.Clone()`), reset a scope key, returning it to a clean state (`DataScopeKey.Reset()`) and registering all scopes it belongs to on another key (`DataScopeKey.RegisterScopes()`).

Scope keys are used to solve the issue of cache keying - any data is cached based on the set of scopes it belongs to, which is implemented by the `DataScopeKey` instance it is assigned. Because of this, `DataScopeKey` implements the proper hash code and equality comparisons functions. Procedurline's caching code uses specifically reserved private instances of scope keys as 
**TODO**

## Helper interfaces
**TODO**