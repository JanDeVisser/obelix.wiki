### Atom life cycle functions

#### Atom creation

There are two functions enabling intervention in the construction and initialization of atoms, `FunctionFactory` and `FunctionNew`. Alternatively, one can provide an API method constructing an atom by allocating memory and calling `data_settype` on the embedded `data_t` structure. In that case, neither `FunctionFactory` or `FunctionNew` needs to be defined; in that case `data_create` will assume that its variable argument list has one element, a pointer to an already existing instance of the type, whose reference counter will be incremented using `data_copy`.

If both `FunctionNew` and `FunctionFactory` are defined for a type, `FunctionFactory` takes precedence.

#### Atom destruction

Atoms are freed (destroyed) using the `data_free` function which calls the `FunctionFree` functions (or _destructors_) of the atom's type and its basetypes. An added level of control is provided by the `free_me` and `free_str` flags in the `data_t` structure. By default, both of these are set by to `Normal`, which means that `data_free` will free the string representation (`free_str`) and atom structure (`free_me`). If set to `DontFreeMe` the string resp. atom structure will not be freed by `data_free`, allowing for the memory to be shared with other data structures. The value `Constant` is only appropriate for the `free_me` flag; if this value is set, the atom is considered _static_ or constant and no destructors will be called and no memory will be freed.

#### `FunctionFactory`

This function, also referred to as a _factory_, allows for full control the construction of an atom. This function is responsible for all memory management and no inheritance is supported. If defined by a type, this function is called when `data_create()` is called for this type. It should allocated memory for the atom. After it returns, `data_settype` will be called on the embedded `data_t` structure. Therefore, if the factory does not call this function itself, the atom is not fully initialized yet and no `data_...` functions can be called on it.

##### Parameters

* `int type` - The type of atom to be created.
* `va_list args` - The variable arguments passed to `data_create`

##### Returns

A new atom of type `type`, or `NULL` or an `exception_t *` in case of errors.

#### `FunctionNew`

Is this function (also referred to as a _constructor_) is defined, memory for the atom is allocated using the size for the type set in the type descriptor, and the embedded `data_t` is initialized using `data_settype`. If the type is a subtype of other type(s), the constructor functions of these basetypes are executed first. Note that no assumptions on the order (depth first or breath first) in which these base type constructors can be made, only that the constructor of a base type will be executed before that of its subtypes.

##### Parameters

* `data_t *data` - Pointer to the memory allocated for the new atom. The signature of an actual implementation may use a pointer to a structure for the actual type.
* `va_list args` - The variable arguments passed to `data_create`

##### Returns

The atom `data` passed in, or `NULL` or any other atom. If the return value is different from the `data` value passed in, no further constructors will be called and the atom is destroyed by calling `data_free` on it. In that case, `data_create` will return the value returned by the constructor. It is recommended practice that this error value is an atom of type `Exception`.

#### `FunctionFree`

Allows for custom cleanup code for the type. The function `data_free` will call the destructors of both the type and all its basetypes, with no guarantee of order except that subtypes will be destroyed before basetypes.

##### Parameters

* `data_t *data` - Pointer to the atom to be destroyed.  The signature of an actual implementation may use a pointer to a structure for the actual type.

##### Returns

`void`
