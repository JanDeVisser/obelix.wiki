### Persistent objects

```
persistent Foo : Bar, Quux
  prop string k key verbose "key"
  prop int i1 required
end
```

```
r = create Foo(k="my key", i1=42)
save r
child = create r:Foo(k="child key", i1=12)
save child

# find returns a single object, or null if there's
# no match, or an error if there is more than one
# match.
c = find Foo where k = "child key"
delete c

# select returns a list of objects. Can be empty.
d = select Foo where ancestor = r
children = select Foo where parent = r

nr = count Foo where ancestor = r
```

```
persistent X
  prop string kx key verbose "key"
end

persistent Y
  prop string ky key verbose "key"
  prop reference rx references X
end

x = ...
y_of_x = select Y references x using rx
```