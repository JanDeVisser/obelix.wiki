### Defines

#### Boolean values

`TRUE=1`  
`FALSE=0`

#### Typed memory allocation

`NEW(t)`

Create a new object of type `t`. Example:  
```
  frob_t *t = NEW(frob_t);
```

`NEWARR(n, t)`

Create an array of `n` objects of type `t`. Example:  
```
frob_t *i = NEWARR(4, frob_t);
```

`NEWDYNARR(t, n, s)`

Create a new object of type `t` which has a trailing dynamic array of type `s`:

   ( (t *) _new( sizeof(t) + (n) * sizeof(s)))

typedef struct _code_label {
  int   code;
  char *label;
} code_label_t;

#define code_label(c)       { .code = c, .label = #c }

typedef void         (*void_t)(void);
typedef void         (*voidptr_t)(void *);
typedef void *       (*voidptrvoidptr_t)(void *);
typedef voidptr_t    visit_t;
typedef voidptr_t    free_t;

typedef void *       (*create_t)(void);
typedef void *       (*vcreate_t)(va_list);
typedef int          (*cmp_t)(const void *, const void *);
typedef unsigned int (*hash_t)(const void *);
typedef void *       (*copy_t)(const void *);
typedef char *       (*tostring_t)(const void *);
typedef void *       (*parse_t)(const char *);
typedef void *       (*copydata_t)(void *, const void *);
typedef void *       (*new_t)(const void *, va_list);
typedef void *       (*reduce_t)(void *, void *);
typedef int          (*read_t)(void *, char *, int);
typedef int          (*write_t)(void *, char *, int);
typedef void         (*obj_visit_t)(void *, visit_t);
typedef void *       (*obj_reduce_t)(void *, reduce_t, void *);

typedef struct _type {
  hash_t     hash;
  tostring_t tostring;
  copy_t     copy;
  free_t     free;
  cmp_t      cmp;
} type_t;

typedef enum _reduce_type {
  RTObjects = 1,
  RTChars = 2,
  RTStrs = 4
} reduce_type_t;

typedef struct _reduce_ctx {
  void           *obj;
  void           *user;
  void           *data;
  long            longdata;
  void_t          fnc;
} reduce_ctx;

OBLCORE_IMPEXP void *          _new(size_t);
OBLCORE_IMPEXP void *          new_array(size_t, size_t);
OBLCORE_IMPEXP void *          new_ptrarray(size_t);
OBLCORE_IMPEXP void *          resize_block(void *, size_t, size_t);
OBLCORE_IMPEXP void *          resize_ptrarray(void *, size_t, size_t);

OBLCORE_IMPEXP int             oblcore_asprintf(char **, const char *, ...);
OBLCORE_IMPEXP int             oblcore_vasprintf(char **, const char *, va_list);
OBLCORE_IMPEXP unsigned int    hash(const void *, size_t);
OBLCORE_IMPEXP unsigned int    hashptr(const void *);
OBLCORE_IMPEXP unsigned int    hashlong(long);
OBLCORE_IMPEXP unsigned int    hashdouble(double);
OBLCORE_IMPEXP unsigned int    hashblend(unsigned int, unsigned int);

OBLCORE_IMPEXP void            initialize_random(void);
OBLCORE_IMPEXP char *          strrand(char *, size_t);
OBLCORE_IMPEXP unsigned int    strhash(const char *);
OBLCORE_IMPEXP char *          strltrim(char *);
OBLCORE_IMPEXP char *          strrtrim(char *);
OBLCORE_IMPEXP char *          strtrim(char *);
OBLCORE_IMPEXP char *          chars(const void *);
OBLCORE_IMPEXP int             atob(const char *);
OBLCORE_IMPEXP char *          btoa(long);
OBLCORE_IMPEXP int             strtoint(const char *, long *);
OBLCORE_IMPEXP char *          oblcore_itoa(long);
OBLCORE_IMPEXP char *          oblcore_dtoa(double);

OBLCORE_IMPEXP int             oblcore_strcasecmp(const char *, const char *);
OBLCORE_IMPEXP int             oblcore_strncasecmp(const char *, const char *, size_t);

OBLCORE_IMPEXP char *          escape(char *, const char *, char);
OBLCORE_IMPEXP char *          unescape(char *, char);
#define c_escape(s)            (escape((s), "\"\\", '\\'))
#define c_unescape(s)          (unescape((s), '\\'))

OBLCORE_IMPEXP char *          label_for_code(code_label_t *, int);
OBLCORE_IMPEXP char *          labels_for_bitmap(code_label_t *, int, char *, size_t);
OBLCORE_IMPEXP int             code_for_label(code_label_t *, char *);

OBLCORE_IMPEXP reduce_ctx *    reduce_ctx_create(void *, void *, void_t);
OBLCORE_IMPEXP reduce_ctx *    reduce_ctx_initialize(reduce_ctx *, void *, void *, void_t);
OBLCORE_IMPEXP reduce_ctx *    collection_hash_reducer(void *, reduce_ctx *);
OBLCORE_IMPEXP reduce_ctx *    collection_add_all_reducer(void *, reduce_ctx *);
OBLCORE_IMPEXP visit_t         collection_visitor(void *, visit_t);

OBLCORE_IMPEXP type_t           type_str;
OBLCORE_IMPEXP type_t           type_int;

#define new(i)                    (_new((i)))
#define stralloc(n)               ((char *) _new((n) + 1))
