# Core Library API

<table>
<tbody>
<tr>
<td><a href="#disposablecache">DisposableCache</a></td>
<td><a href="#idisposablecache">IDisposableCache</a></td>
</tr>
<tr>
<td><a href="#asyncdisposable">AsyncDisposable</a></td>
<td><a href="#asyncdisposable\`1">AsyncDisposable\`1</a></td>
</tr>
<tr>
<td><a href="#asyncdisposableobject">AsyncDisposableObject</a></td>
<td><a href="#asyncdisposableobject\`1">AsyncDisposableObject\`1</a></td>
</tr>
<tr>
<td><a href="#disposable">Disposable</a></td>
<td><a href="#disposable\`1">Disposable\`1</a></td>
</tr>
<tr>
<td><a href="#disposableobject">DisposableObject</a></td>
<td><a href="#disposableobject\`1">DisposableObject\`1</a></td>
</tr>
<tr>
<td><a href="#iasyncdisposable\`1">IAsyncDisposable\`1</a></td>
<td><a href="#iasyncdisposableobject">IAsyncDisposableObject</a></td>
</tr>
<tr>
<td><a href="#idisposable\`1">IDisposable\`1</a></td>
<td><a href="#idisposableobject">IDisposableObject</a></td>
</tr>
<tr>
<td><a href="#dependencymanagementexception">DependencyManagementException</a></td>
<td><a href="#asyncinitializable\`1">AsyncInitializable\`1</a></td>
</tr>
<tr>
<td><a href="#iasyncinitializable">IAsyncInitializable</a></td>
<td><a href="#iasyncinitializable\`1">IAsyncInitializable\`1</a></td>
</tr>
<tr>
<td><a href="#iinitializable">IInitializable</a></td>
<td><a href="#iinitializable\`1">IInitializable\`1</a></td>
</tr>
<tr>
<td><a href="#initializable\`1">Initializable\`1</a></td>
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


## AsyncDisposable\`1

### Constructor(value, dispose, asyncDispose)

| Name         | Description                                                                                            |
| ------------ | ------------------------------------------------------------------------------------------------------ |
| value        | *\`0*<br>The value to dispose.                                                                         |
| dispose      | *System.Func{\`0,System.Threading.Tasks.ValueTask}*<br>The action to perform when disposing the value. |
| asyncDispose | *System.Action{\`0,System.Boolean}*<br>The action to perform when disposing the value asynchronously.  |


## AsyncDisposableObject


## AsyncDisposableObject\`1

### Constructor(value, dispose, asyncDispose)

| Name         | Description                                                                                            |
| ------------ | ------------------------------------------------------------------------------------------------------ |
| value        | *\`0*<br>The value to dispose.                                                                         |
| dispose      | *System.Func{\`0,System.Threading.Tasks.ValueTask}*<br>The action to perform when disposing the value. |
| asyncDispose | *System.Action{\`0,System.Boolean}*<br>The action to perform when disposing the value asynchronously.  |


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


## Disposable\`1

### Constructor(value, dispose)

| Name    | Description                                                                            |
| ------- | -------------------------------------------------------------------------------------- |
| value   | *\`0*<br>The value to dispose.                                                         |
| dispose | *System.Action{\`0,System.Boolean}*<br>The action to perform when disposing the value. |


## DisposableObject


## DisposableObject\`1

### Constructor(value, dispose)

| Name    | Description                                                                            |
| ------- | -------------------------------------------------------------------------------------- |
| value   | *\`0*<br>The value to dispose.                                                         |
| dispose | *System.Action{\`0,System.Boolean}*<br>The action to perform when disposing the value. |


## IAsyncDisposable\`1

An <a href="#system.iasyncdisposable">System.IAsyncDisposable</a> object which, when disposed, can disposed a Value object asynchronously.

#### Type Parameters

- T - The type of the Value object.

#### Remarks

Use <a href="#iasyncdisposable\`1">IAsyncDisposable\`1</a>, if your object does not implement <a href="#system.iasyncdisposable">System.IAsyncDisposable</a>, but you need to implement it externally.

#### See also

- <a href="#system.idisposable">System.IDisposable</a>

- <a href="#system.iasyncdisposable">System.IAsyncDisposable</a>

- <a href="#idisposable\`1">IDisposable\`1</a>

### Value

The object T to dispose.


## IAsyncDisposableObject

### IsDisposed

Gets a value indicating whether this instance is disposed.

#### Value

True if this instance is disposed, false otherwise.


## IDisposable\`1

An <a href="#system.idisposable">System.IDisposable</a> object which, when disposed, can disposed a Value object.

#### Type Parameters

- T - The type of the Value object.

#### Remarks

Use <a href="#idisposable\`1">IDisposable\`1</a>, if your object does not implement <a href="#system.idisposable">System.IDisposable</a>, but you need to implement it externally.

#### See also

- <a href="#system.idisposable">System.IDisposable</a>

- <a href="#system.iasyncdisposable">System.IAsyncDisposable</a>

- <a href="#iasyncdisposable\`1">IAsyncDisposable\`1</a>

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


## AsyncInitializable\`1

#### See also

- <a href="#iasyncinitializable\`1">IAsyncInitializable\`1</a>

### Constructor(value, asyncInitialize, initialize)

| Name            | Description                                                                                   |
| --------------- | --------------------------------------------------------------------------------------------- |
| value           | *\`0*<br>The value object.                                                                    |
| asyncInitialize | *System.Func{\`0,System.Threading.Tasks.ValueTask}*<br>The asynchronous initializes delegate. |
| initialize      | *System.Action{\`0}*<br>The initializes delegate.                                             |


## IAsyncInitializable

An <a href="#iinitializable">IInitializable</a> object that can be initialized after creation asynchronously.

#### See also

- <a href="#iinitializable">IInitializable</a>

- <a href="#iinitializable\`1">IInitializable\`1</a>

- <a href="#iasyncinitializable\`1">IAsyncInitializable\`1</a>

### InitializeAsync

Initializes the object asynchronously.

#### Returns

A task that represents the asynchronous operation.


## IAsyncInitializable\`1

An <a href="#iasyncinitializable">IAsyncInitializable</a> object which, after creation, can initialize a Value object asynchronously.

#### Type Parameters

- T - The type of the Value object.

#### Remarks

Use <a href="#iasyncinitializable\`1">IAsyncInitializable\`1</a>, if your object does not implement <a href="#iasyncinitializable">IAsyncInitializable</a>, but you need to implement it externally.

#### See also

- <a href="#iinitializable">IInitializable</a>

- <a href="#iinitializable\`1">IInitializable\`1</a>

- <a href="#iasyncinitializable">IAsyncInitializable</a>


## IInitializable

An <a href="#iinitializable">IInitializable</a> object that can be initialized after creation.

#### See also

- <a href="#iinitializable\`1">IInitializable\`1</a>

- <a href="#iasyncinitializable">IAsyncInitializable</a>

- <a href="#iasyncinitializable\`1">IAsyncInitializable\`1</a>

### Initialize

Initializes the object.


## IInitializable\`1

An <a href="#iinitializable">IInitializable</a> object which, after creation, can initialize a Value object.

#### Type Parameters

- T - The type of the Value object.

#### Remarks

Use <a href="#iinitializable\`1">IInitializable\`1</a>, if your object does not implement <a href="#iinitializable">IInitializable</a>, but you need to implement it externally.

#### See also

- <a href="#iinitializable">IInitializable</a>

- <a href="#iasyncinitializable">IAsyncInitializable</a>

- <a href="#iasyncinitializable\`1">IAsyncInitializable\`1</a>

### Value

An object for initialization.


## Initializable\`1

#### See also

- <a href="#iinitializable\`1">IInitializable\`1</a>

### Constructor(value, initialize)

| Name       | Description                                       |
| ---------- | ------------------------------------------------- |
| value      | *\`0*<br>The value object.                        |
| initialize | *System.Action{\`0}*<br>The initializes delegate. |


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

# Composition Library API

<table>
<tbody>
<tr>
<td><a href="#component">Component</a></td>
<td><a href="#icomponent">IComponent</a></td>
</tr>
<tr>
<td><a href="#composite">Composite</a></td>
<td><a href="#icomposite">IComposite</a></td>
</tr>
<tr>
<td><a href="#ireadonlycomposite">IReadOnlyComposite</a></td>
</tr>
</tbody>
</table>


## Component

This is a object that is stored in the <a href="#dependencymanagement.composition.composites.icomposite">DependencyManagement.Composition.Composites.IComposite</a>. Also, this object is disposable (asynchronously too). His lifetime is managed by the <a href="#dependencymanagement.composition.composites.icomposite">DependencyManagement.Composition.Composites.IComposite</a>.


## IComponent

This is a object that is stored in the <a href="#dependencymanagement.composition.composites.icomposite">DependencyManagement.Composition.Composites.IComposite</a>. Also, this object is disposable (asynchronously too). His lifetime is managed by the <a href="#dependencymanagement.composition.composites.icomposite">DependencyManagement.Composition.Composites.IComposite</a>.


## Composite

 The <a href="#composite">Composite</a> is thread-safe.


## IComposite

 Also can be used for add, and remove <a href="#dependencymanagement.composition.components.icomponent">DependencyManagement.Composition.Components.IComponent</a>.

#### Remarks



### Add\`\`1(component)

Add <a href="#dependencymanagement.composition.components.icomponent">DependencyManagement.Composition.Components.IComponent</a> to <a href="#icomposite">IComposite</a>.

| Name | Description |
| ---- | ----------- |
| component | *\`\`0*<br><a href="#dependencymanagement.composition.components.icomponent">DependencyManagement.Composition.Components.IComponent</a> to add. |

#### Type Parameters

- T - Type of <a href="#dependencymanagement.composition.components.icomponent">DependencyManagement.Composition.Components.IComponent</a>.

### Clear\`\`1

Clear all  from this <a href="#icomposite">IComposite</a>, or his father with T type.

#### Type Parameters

- T - Type of <a href="#dependencymanagement.composition.components.icomponent">DependencyManagement.Composition.Components.IComponent</a>.

### Remove\`\`1(component)

Remove first component from this <a href="#icomposite">IComposite</a>, or his father.

| Name | Description |
| ---- | ----------- |
| component | *\`\`0*<br><a href="#dependencymanagement.composition.components.icomponent">DependencyManagement.Composition.Components.IComponent</a> to remove. |

#### Type Parameters

- T - Type of component.

#### Returns

True if component was contains, and removed, false otherwise.


## IReadOnlyComposite

This is a IoC container that can be used to resolve <a href="#dependencymanagement.composition.components.icomponent">DependencyManagement.Composition.Components.IComponent</a>.

#### Remarks

When <a href="#dependencymanagement.composition.components.icomponent">DependencyManagement.Composition.Components.IComponent</a> is added to <a href="#icomposite">IComposite</a>, composite is started controlled his lifetime. When <a href="#dependencymanagement.composition.components.icomponent">DependencyManagement.Composition.Components.IComponent</a> is removed from <a href="#icomposite">IComposite</a>, composite is too controlled his lifetime. When <a href="#icomposite">IComposite</a> is disposed, all components are disposed too, if this <a href="#icomposite">IComposite</a> father is not contains they.


# Injection Library API

<table>
<tbody>
</tbody>
</table>


# Modularity Library API

<table>
<tbody>
</tbody>
</table>
