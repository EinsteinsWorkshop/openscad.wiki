See https://github.com/openscad/openscad/pull/792 and https://github.com/openscad/openscad/issues/814

OpenSCAD now support list comprehensions.
List comprehensions implement map and filter functionality over ranges and lists.
In addition, concat() can be used to concatenate lists.

Syntax:


```
list1 = [1,2,-1,5,4];
list2 = [11,12];

max(list1); // Returns 5
min(list1); // Returns -1
concat(list1,list2); // Returns [1,2,-1,5,4,11,12]
list3 = 2*list2; // Returns [22,24];
[for (i=list1) 2*i]; // Returns [2,4,-2,10,8]
[for (i=list1) if(i>0) 2*i]; // Returns [2,4,10,8]
```

# Examples

## Rolling trefoil knot

