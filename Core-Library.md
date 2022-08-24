# Core Library References

<table>
<tbody>
<tr>
<td><a href="#disposablecache">DisposableCache</a></td>
<td><a href="#idisposablecache">IDisposableCache</a></td>
</tr>
<tr>
<td><a href="#asyncdisposable">AsyncDisposable</a></td>
<td><a href="#asyncdisposable{T}">AsyncDisposable{T}</a></td>
</tr>
<tr>
<td><a href="#asyncdisposableobject">AsyncDisposableObject</a></td>
<td><a href="#asyncdisposableobject{T}">AsyncDisposableObject{T}</a></td>
</tr>
<tr>
<td><a href="#disposable">Disposable</a></td>
<td><a href="#disposable{T}">Disposable{T}</a></td>
</tr>
<tr>
<td><a href="#disposableobject">DisposableObject</a></td>
<td><a href="#disposableobject{T}">DisposableObject{T}</a></td>
</tr>
<tr>
<td><a href="#iasyncdisposable{T}">IAsyncDisposable{T}</a></td>
<td><a href="#iasyncdisposableobject">IAsyncDisposableObject</a></td>
</tr>
<tr>
<td><a href="#idisposable{T}">IDisposable{T}</a></td>
<td><a href="#idisposableobject">IDisposableObject</a></td>
</tr>
<tr>
<td><a href="#dependencymanagementexception">DependencyManagementException</a></td>
<td><a href="#asyncinitializable{T}">AsyncInitializable{T}</a></td>
</tr>
<tr>
<td><a href="#iasyncinitializable">IAsyncInitializable</a></td>
<td><a href="#iasyncinitializable{T}">IAsyncInitializable{T}</a></td>
</tr>
<tr>
<td><a href="#iinitializable">IInitializable</a></td>
<td><a href="#iinitializable{T}">IInitializable{T}</a></td>
</tr>
<tr>
<td><a href="#initializable{T}">Initializable{T}</a></td>
<td><a href="#throwutils">ThrowUtils</a></td>
</tr>
</tbody>
</table>


## DisposableCache

### DisposeCore(System.Boolean)

### DisposeCoreAsync

### GetEnumerator

### TryAdd(System.Object)

### TryRemove(System.Object)


## IDisposableCache

A cache that stores not null, <a href="#system.idisposable">System.IDisposable</a> or <a href="#system.iasyncdisposable">System.IAsyncDisposable</a> objects, which, when the cache <a href="#idisposablecache.dispose()">IDisposableCache.Dispose()</a> or <a href="#idisposablecache.disposeasync()">IDisposableCache.DisposeAsync()</a> method invoked, they also disposed.

#### Remarks

Use <a href="#idisposablecache">IDisposableCache</a> when you need to collect a large number of not null, <a href="#system.idisposable">System.IDisposable</a> or <a href="#system.iasyncdisposable">System.IAsyncDisposable</a> objects, and then dispose them safely and simultaneously, or enumerable them.

### TryAdd(item)

Trying to add an item to the cache. If the item is not null, <a href="#idisposablecache.dispose()">IDisposableCache.Dispose()</a> or <a href="#idisposablecache.disposeasync()">IDisposableCache.DisposeAsync()</a> object it will be added to the cache, false otherwise.

| Name | Description                                                  |
| ---- | ------------------------------------------------------------ |
| item | *System.Object*<br>An object that can be added to the cache. |

#### Returns

True if the object was added to the cache, false otherwise.

*System.ObjectDisposedException:* Thrown if the cache has already been disposed yet.

### TryRemove(item)

Trying to remove an item to the cache. If the item is null, or it will not be added to the cache, false otherwise.

| Name | Description                                                      |
| ---- | ---------------------------------------------------------------- |
| item | *System.Object*<br>An object that can be removed from the cache. |

#### Returns

True if the object was removed from the cache, false otherwise.


## AsyncDisposable

### DisposeCore(disposing)

Releases unmanaged and (optionally) managed resources.

| Name      | Description                                                                                                              |
| --------- | ------------------------------------------------------------------------------------------------------------------------ |
| disposing | *System.Boolean*<br>True to release both managed and unmanaged resources, and False to release only unmanaged resources. |

### DisposeCoreAsync

Releases managed resources asynchronously.

#### Returns

A <a href="#system.threading.tasks.valuetask">System.Threading.Tasks.ValueTask</a> that represents the asynchronous operation.

### IsDisposed

Gets a value indicating whether this instance is disposed.

#### Value

True if this instance is disposed, and otherwise, false.


## AsyncDisposable{T}

### Constructor(value, dispose, asyncDispose)

| Name         | Description                                                                                            |
| ------------ | ------------------------------------------------------------------------------------------------------ |
| value        | *{T}*<br>The value to dispose.                                                                         |
| dispose      | *System.Func{{T},System.Threading.Tasks.ValueTask}*<br>The action to perform when disposing the value. |
| asyncDispose | *System.Action{{T},System.Boolean}*<br>The action to perform when disposing the value asynchronously.  |


## AsyncDisposableObject


## AsyncDisposableObject{T}

### Constructor(value, dispose, asyncDispose)

| Name         | Description                                                                                            |
| ------------ | ------------------------------------------------------------------------------------------------------ |
| value        | *{T}*<br>The value to dispose.                                                                         |
| dispose      | *System.Func{{T},System.Threading.Tasks.ValueTask}*<br>The action to perform when disposing the value. |
| asyncDispose | *System.Action{{T},System.Boolean}*<br>The action to perform when disposing the value asynchronously.  |


## Disposable

### Constructor

Initializes a new instance of the <a href="#disposable">Disposable</a> class.

### DisposeCore(disposing)

Releases unmanaged and (optionally) managed resources.

| Name      | Description                                                                                                              |
| --------- | ------------------------------------------------------------------------------------------------------------------------ |
| disposing | *System.Boolean*<br>True to release both managed and unmanaged resources, and False to release only unmanaged resources. |

### IsDisposed

Gets a value indicating whether this instance is disposed.

#### Value

True if this instance is disposed, and otherwise, false.


## Disposable{T}

### Constructor(value, dispose)

| Name    | Description                                                                            |
| ------- | -------------------------------------------------------------------------------------- |
| value   | *{T}*<br>The value to dispose.                                                         |
| dispose | *System.Action{{T},System.Boolean}*<br>The action to perform when disposing the value. |


## DisposableObject


## DisposableObject{T}

### Constructor(value, dispose)

| Name    | Description                                                                            |
| ------- | -------------------------------------------------------------------------------------- |
| value   | *{T}*<br>The value to dispose.                                                         |
| dispose | *System.Action{{T},System.Boolean}*<br>The action to perform when disposing the value. |


## IAsyncDisposable{T}

An <a href="#system.iasyncdisposable">System.IAsyncDisposable</a> object which, when disposed, can disposed a Value object asynchronously.

#### Type Parameters

- T - The type of the Value object.

#### Remarks

Use <a href="#iasyncdisposable{T}">IAsyncDisposable{T}</a>, if your object does not implement <a href="#system.iasyncdisposable">System.IAsyncDisposable</a>, but you need to implement it externally.

#### See also

- <a href="#system.idisposable">System.IDisposable</a>

- <a href="#system.iasyncdisposable">System.IAsyncDisposable</a>

- <a href="#idisposable{T}">IDisposable{T}</a>

### Value

The object T to dispose.


## IAsyncDisposableObject

### IsDisposed

Gets a value indicating whether this instance is disposed.

#### Value

True if this instance is disposed, false otherwise.


## IDisposable{T}

An <a href="#system.idisposable">System.IDisposable</a> object which, when disposed, can disposed a Value object.

#### Type Parameters

- T - The type of the Value object.

#### Remarks

Use <a href="#idisposable{T}">IDisposable{T}</a>, if your object does not implement <a href="#system.idisposable">System.IDisposable</a>, but you need to implement it externally.

#### See also

- <a href="#system.idisposable">System.IDisposable</a>

- <a href="#system.iasyncdisposable">System.IAsyncDisposable</a>

- <a href="#iasyncdisposable{T}">IAsyncDisposable{T}</a>

### Value

The object T to dispose.


## IDisposableObject

An object with disposed status.

### IsDisposed

Gets a value indicating whether this instance is disposed.

#### Value

True if this instance is disposed, false otherwise.


## DependencyManagementException

An core exception class for the dependency management libraries.

#### Remarks

If you want to catch all exceptions related to dependency management libraries only, use this exception class type in error catching.

### Constructor(message, inner)

| Name    | Description                                                              |
| ------- | ------------------------------------------------------------------------ |
| message | *System.String*<br>The message with the information about the exception. |
| inner   | *System.Exception*<br>The inner exception.                               |

### Constructor(message)

| Name    | Description                                                              |
| ------- | ------------------------------------------------------------------------ |
| message | *System.String*<br>The message with the information about the exception. |


## AsyncInitializable{T}

#### See also

- <a href="#iasyncinitializable{T}">IAsyncInitializable{T}</a>

### Constructor(value, asyncInitialize, initialize)

| Name            | Description                                                                                   |
| --------------- | --------------------------------------------------------------------------------------------- |
| value           | *{T}*<br>The value object.                                                                    |
| asyncInitialize | *System.Func{{T},System.Threading.Tasks.ValueTask}*<br>The asynchronous initializes delegate. |
| initialize      | *System.Action{{T}}*<br>The initializes delegate.                                             |


## IAsyncInitializable

An <a href="#iinitializable">IInitializable</a> object that can be initialized after creation asynchronously.

#### See also

- <a href="#iinitializable">IInitializable</a>

- <a href="#iinitializable{T}">IInitializable{T}</a>

- <a href="#iasyncinitializable{T}">IAsyncInitializable{T}</a>

### InitializeAsync

Initializes the object asynchronously.

#### Returns

A task that represents the asynchronous operation.


## IAsyncInitializable{T}

An <a href="#iasyncinitializable">IAsyncInitializable</a> object which, after creation, can initialize a Value object asynchronously.

#### Type Parameters

- T - The type of the Value object.

#### Remarks

Use <a href="#iasyncinitializable{T}">IAsyncInitializable{T}</a>, if your object does not implement <a href="#iasyncinitializable">IAsyncInitializable</a>, but you need to implement it externally.

#### See also

- <a href="#iinitializable">IInitializable</a>

- <a href="#iinitializable{T}">IInitializable{T}</a>

- <a href="#iasyncinitializable">IAsyncInitializable</a>


## IInitializable

An <a href="#iinitializable">IInitializable</a> object that can be initialized after creation.

#### See also

- <a href="#iinitializable{T}">IInitializable{T}</a>

- <a href="#iasyncinitializable">IAsyncInitializable</a>

- <a href="#iasyncinitializable{T}">IAsyncInitializable{T}</a>

### Initialize

Initializes the object.


## IInitializable{T}

An <a href="#iinitializable">IInitializable</a> object which, after creation, can initialize a Value object.

#### Type Parameters

- T - The type of the Value object.

#### Remarks

Use <a href="#iinitializable{T}">IInitializable{T}</a>, if your object does not implement <a href="#iinitializable">IInitializable</a>, but you need to implement it externally.

#### See also

- <a href="#iinitializable">IInitializable</a>

- <a href="#iasyncinitializable">IAsyncInitializable</a>

- <a href="#iasyncinitializable{T}">IAsyncInitializable{T}</a>

### Value

An object for initialization.


## Initializable{T}

#### See also

- <a href="#iinitializable{T}">IInitializable{T}</a>

### Constructor(value, initialize)

| Name       | Description                                       |
| ---------- | ------------------------------------------------- |
| value      | *{T}*<br>The value object.                        |
| initialize | *System.Action{{T}}*<br>The initializes delegate. |


## ThrowUtils

Utility class for working with exceptions for the dependency management.

### ThrowIfDisposed(condition, message, innerException)

Throws an exception if the condition is true.

| Name           | Description                                 |
| -------------- | ------------------------------------------- |
| condition      | *System.Boolean*<br>The condition to check. |
| message        | *System.String*<br>The message to throw.    |
| innerException | *System.Exception*<br>The inner exception.  |

*System.ObjectDisposedException:* Thrown if the condition is true.

### ThrowIfNull(object, message, innerException)

Throws an exception if the object is null.

| Name           | Description                                |
| -------------- | ------------------------------------------ |
| object         | *System.Object*<br>The object to check.    |
| message        | *System.String*<br>The message to throw.   |
| innerException | *System.Exception*<br>The inner exception. |

*System.ArgumentNullException:* Thrown if the object is null.
