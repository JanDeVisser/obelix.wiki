Data atoms are "subclasses" of `data_t`:

```c
typedef struct _data {
  int               type;
  free_semantics_t  free_me;
  free_semantics_t  free_str;
  int               refs;
  char             *str;
} data_t;
```

The `type` field holds an integer indicating the type of the atom. It references an instance of the type description, encoded in a `typedescr_t`. The type description implements the behavior of the atom.

The key part of the type description is the `vtable` which holds function pointers to the various functions implementing the type. Every function in the vtable has an integer function id.

[[Life cycle functions|lifecycle]]
[[Context management|ctxmgmt]]
[[Queries|query]]

Function ID          |Signature
---------------------|--------------------------------------------------------
FunctionCopy         |
FunctionCmp          |
FunctionToString     |
FunctionStaticString |
FunctionAllocString  |
FunctionFltValue     |
FunctionIntValue     |
FunctionEncode       |
FunctionParse        |
FunctionCast         |
FunctionHash         |
FunctionLen          |
FunctionResolve      |
FunctionCall         |
FunctionSet          |
FunctionRead         |
FunctionWrite        |
FunctionOpen         |
FunctionIter         |
FunctionHasNext      |
FunctionNext         |
FunctionDecr         |
FunctionIncr         |
FunctionVisit        |
FunctionReduce       |
FunctionIs           |
FunctionQuery        |
FunctionPush         |
FunctionPop          |
FunctionConstructor  |
FunctionInterpolate  |
FunctionUsr1         |
