### Context management

Comparable to Python's `with ... as ...` functionality, but also has similarities with a Java `try ... finally ...` block. If an atom is designated as a _context manager_ for a block, its `FunctionEnter` function will be called. When the block ends, either though normal execution or because an exception is thrown, its `FunctionLeave` is called.

Examples are a text file being opened by `FunctionEnter` and closed by `FunctionLeave`.

Exact details of context manager assignment depend on the embedding system. In the `obelix` language all management, including the calls to `FunctionEnter` and `FunctionLeave`, is done by its virtual machine instructions. It would probably be prudent to push some of this down into the `data_t` API. This is easier said than done because currently the semantics depend on error handling code in the VM.

#### `FunctionEnter`

Sets up the context managed by a context manager.

##### Parameters

* `data_t *data` - The atom acting as context manager.

##### Returns

Any atom, but an atom of type `Exception` indicates an error.

##### `FunctionLeave`

Cleans up the context block managed by a context manager.

##### Parameters

* `data_t *data` - The atom acting as context manager.
* `data_t *error` - Indicates how the context block terminated. If the block terminated normally, this value is equal to `data_false`, the boolean false atom. Otherwise an `Exception` atom describing the error condition is passed.

##### Returns

* If `error` was `data_false()`: Any atom, but an atom of type `Exception` indicates an error.
* Else: Returning a non-`Exception` results in the error status being cleared, i.e. the error passed in is considered to be handled.
