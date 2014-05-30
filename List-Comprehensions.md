
See https://github.com/openscad/openscad/pull/792

OpenSCAD functions are very limited. They basically evaluate one single expression, which does not include e.g. using for loops. Generating lists of content is this pretty hard.

One idea on how to improve this is to implement list comprehension. These are well-known constructs in languages like e.g. Python. Typical list comprehension functions would be e.g. map, reduce, filter.

Syntax needs to be discussed.
One random suggestion:
```
list=[10,20,30,40,50];
function(list) = for (item=list) yield sin(item);

newlist = function(list); // returns [0.17364817766693033, 0.3420201433256687, 0.49999999999999994, 0.6427876096865393, 0.766044443118978]
```
..or more terse, e.g.: ```function(list) = [sin(item) for item in list];```
