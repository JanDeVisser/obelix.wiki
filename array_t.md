## Constructor functions

### `array_t * array_create(int capacity)`

Creates a new `array_t` with initial capacity `capacity`. Once the array's
capacity is reached, i.e. the array's size is the same as the capacity, the
capacity will be doubled. The array will have no element type assigned to it.
The most important consequence of that is that removing elements from the array
will not result in the element being freed.

### `array_t * array_copy(array_t *src)`

Performs a 'soft' copy of the array `src`, i.e. increases its reference count
by one.

### `array_t * array_split(const char *s, const char *sep)`

Creates an array of plain C (`char *`) strings by splitting `s` at instances of
`sep`. This function _always_ returns an array; if the input string `s` is
`NULL` or has length 0, an array of size 0 will be returned. If `s` starts with
`sep`, the first element of the returned array will be the empty string (`""`).
Likewise, if the `s` ends with `sep`, the last element of the returned array
will be the empty string. If there are consecutive occurences of `sep` the
array will have empty strings at the corresponding entries.

The returned array will have `type_str` as it's element type, and the elements
will be freed by `array_free`, `array_clear`, and by `array_set` (when
overwriting an existing entry). Therefore care should be taken when retrieving
strings from the array.

### `array_t * array_slice(const array_t *, int, int)`

Returns a new array that is a subset of an existing array. Array elements
are copied as-is; no free functions are being called. The return array
has the same hash, cmp, and tostring functions as the existing array, but
not the free function. This allows the slice array to be used for processing
activities and safely deleted at the end of those without destroying the
data held in it.

##### Parameters
* `array` The array to return a subset of.
* `from` The index to start copying from.
* `num` The number of elements to copy. If less or equal to zero, the tail of
the array from the `from` index up to index `-num` will be copied.

##### Returns
A newly created array with the same element type as `array`, but with no free
function set (meaning that the original array retains ownership), and the 
element pointers copied from <i>array</i> according to the index specification.
If `from` is beyond the end of the array, or if no elements would be copied, `NULL` is returned.

### `void array_free(array_t *)`

## Array manipulation functions

### `array_t * array_set_type(array_t *, const type_t *)`
### `array_t * array_set_free(array_t *, free_t)`
### `array_t * array_set_cmp(array_t *, cmp_t)`
### `array_t * array_set_hash(array_t *, hash_t)`
### `array_t * array_set_tostring(array_t *, tostring_t)`
### `array_t * array_clear(array_t *)`
### `int array_set(array_t *, int, void *)`
### `void * array_pop(array_t *)`
### `array_t * array_add_all(array_t *, array_t *)`

## Array 

### `void * array_get(const array_t *, int)`
### `unsigned int array_hash(const array_t *)`
### `int array_capacity(const array_t *)`
### `struct _str * array_tostr(const array_t *)`
### `char * array_tostring(array_t *)`
### `array_size(a)`

# Array iteration functions

### `void * array_reduce(array_t *, reduce_t, void *)`
### `void * array_reduce_chars(array_t *, reduce_t, void *)`
### `void * array_reduce_str(array_t *, reduce_t, void *)`
### `array_t * array_visit(array_t *, visit_t)`
### `array_t * array_start(array_t *)`
### `array_t * array_end(array_t *)`
### `void * array_current(array_t *)`
### `int array_has_next(array_t *)`
### `int array_has_prev(array_t *)`
### `void * array_next(array_t *)`
### `void * array_prev(array_t *)`

## Helper defines

### `array_set_int(a, i, v)`
### `array_get_int(a, i)`
### `array_push(a, d)`
###` array_empty(a)`
### `array_notempty(a)`
### `str_array_create(i)`
### `str_array_get(a, i)`
### `array_join(a, g)`
