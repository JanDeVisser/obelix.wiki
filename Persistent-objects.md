### Persistent objects

```
persistent Foo : Bar, Quux
  prop string k key verbose "key"
  prop int i1 required
end
```

```
root = create Foo(k="my key", i1=42)
save root
child = create root:Foo(k="child key", i1=12)
save child

c = select Foo where k = "child key"
delete c
```

