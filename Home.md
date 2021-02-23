# draft


## basics

the natural order is
```
predicate subject object
```


## literal

a literal triple is 
```
[subject predicate object]
```


## anonymous instances

a simple word creates an anonymous instance
```
p s o
```
	
creates
```
[ p/0 isa p ]
[ s/0 isa s ]
[ o/0 isa o ]

[ s/0 p/0 o/0 ]
```


## labels

the instance can be labelled for later use
```
a x:b c
d x e
```

creates
```
[ a/0 isa a ]
[ b/0 isa b ]
[ c/0 isa c ]
[ d/0 isa d ]
[ e/0 isa e ]

[ b/0 a/0 c/0 ]
[ b/0 d/0 e/0 ]
```

`x` now references `b/0`



## names

named instances are created with a slash
```
a/pred b c
```
	
creates
```
[ a/pred isa a ]
[ b/0 isa b ]
[ c/0 isa c ]

[ b/0 a/pred c/0 ]
```


## quotes

a quoted word makes a direct reference
```
'a b c
```
	
creates
```
[ b/0 isa b ]
[ c/0 isa c ]

[ b/0 a c/0 ]
```


## isa & gen

a concept is a collection of instances

* `'isa` describes an is-an-instance-of relation
* `'gen` describes an is-a-generalization-of relation
```
'isa 'felix 'cat
'gen 'animal 'cat
```

felix belongs to the cat collection

every instance of cat is an instance of animal






