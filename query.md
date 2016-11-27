### Queries

A very common code pattern is the following:
```
  Open Connector
  Query Connector Using Parameters
  While More Results
    Handle Result
  Close Connector
```

This pattern appears when 'grepping' text files, executing SQL statements, and in many other cases. In order to make this pattern easier to implement, one can use the [[Context management|ctxmgmt]] and query functions of atom types.

The context management infrastructure handles the setting up of connectors and the associated error handling. The `FunctionQuery` function then handles the querying and iterating over the results.

#### FunctionQuery

This function returns an [[iterator]] atom based on a query of an atom. Examples would be SQL queries on a database connection atom, or a regular expression or substring query on a text file atom. The query is often a string (text), but can be any atom type - a `Regexp` is another example.

Many queries in real life are parameterized, and parameterization is often recommended for performance or data security (SQL injection for example) reasons. Therefore it is recommended that the iterator returned by `FunctionQuery` implements `FunctionInterpolate`.

##### Parameters

* `data_t *data` - Connector atom to be queried
* `data_t *query` - Query atom

##### Returns

An atom implementing the `Iterator` interface, or an `Exception` in case of error. Note that the `Iterator` does not necessary have to be ready for iteration right away; it is possible that parameters must be interpolated using `FunctionInterpolate` before iteration can successfully start.

#### `FunctionInterpolate`

Allows for a parameterized atom to be initialized using run-time values. An example is binding run-time values to a SQL prepared statement.

##### Parameters

* `data_t *data` - Atom to interpolate the parameters into.
* `array_t *parameters` - Array of positional parameters to be interpolated.
* `dict_t *kwparams` - Name/value pairs of named parameters to be interpolated.

##### Returns

The input atom `data` with the parameters interpolated, or an atom of type `Exception` in case of an error.

#### Method `Connector.query`

The `query` method is bound to atoms of any type, and will combine the invokation of `FunctionQuery` on a connector and `FunctionInterpolate` on the returned iterator.

##### Positional parameters

1. `data_t *query` - The query to pass to `FunctionQuery`.
2. `data_t *parameters` - Positional parameters passed into the iterator's `FunctionQuery`.
3. ...

##### Keyword parameters

Passed into the iterator's `FunctionInterpolate` as keyword parameters.

##### Returns

An `Iterator` atom encapsulating the given query and parameters against the `Connector` `self`.
