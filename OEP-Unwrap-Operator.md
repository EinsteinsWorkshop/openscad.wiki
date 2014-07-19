The unwrap operator, `&`, is used to unwrap a list object and add each item into an argument list, in five different contexts.

### In a Function Definition
We need a way to write functions that accept a variable number of positional arguments. This is an advanced feature that will be primarily
used by people writing library functions. Right now, a variadic
function like `append` can only be implemented in C++, we can't define
functions like this in the new "openscad/scad-utils" library. But we'd
like to be able to do this.

This is done by using `&` to mark the final parameter in a function definition. The final parameter matches zero or more positional parameters, which are placed in a list.

    function f(a, b, &rest) = ...;

With this definition, `f(1,2,3,4,5)` is equivalent to `f(a=1,b=2,rest=[3,4,5])`.

### In a Function Call
Using the `&` operator, a list value can be unwrapped, and each element inserted as a separate positional parameter into a function call. For example, given `x=[1,2,3]`, then `f(0,&x,4)` is equivalent to `f(0,1,2,3,4)`.

Once again, this is intended as an advanced feature for library implementors. Consider that for generalized extrusion, we'd like to be able to pass functions as arguments to library functions. Let's assume that feature is available, and we have been passed a function `f` as an argument. We don't know how many arguments it takes (this can vary at each call), but we need to call it with an argument list `args`, which have also been passed to us. Here's how that is written:

    function apply(f, &args) = f(&args);

### In a List Literal
The unwrap operator can be used within a list literal.
For example, `[1,&[2,3,4],5]` is equivalent to `[1,2,3,4,5]`,
and `[&a,&b]` is equivalent to `append(a,b)`.

### In a List Comprehension
The unwrap operator can be applied to the final expression in a list comprehension. This makes list comprehensions significantly more powerful.

Here is how the `append` function can be implemented as a library function:

    function append(&args) = [for (a=args) &a];

Here's a useful idiom for using unwrap in a list comprehension for constructing arguments to `polyhedron`. Look at the `vertices=` and `indices=` lines:

    r = 10;
    h = 20;
    w = 2;
    s = 2;
    step = 4;
    vertices = [for (a=[0:step:360]) &[
      [r*cos(a), r*sin(a), 0],
      [r*cos(a), r*sin(a), h + s*sin(a*6)],
      [(r-w)*cos(a), (r-w)*sin(a), h + s*sin(a*6)],
      [(r-w)*cos(a), (r-w)*sin(a), 0]
    ]];
    nv = 4*360/step;
    indices = [for (a=[0:360/step]) &[
      [(4*a+0)%nv, (4*a+1)%nv, (4*a+5)%nv, (4*a+4)%nv],
      [(4*a+1)%nv, (4*a+2)%nv, (4*a+6)%nv, (4*a+5)%nv],
      [(4*a+2)%nv, (4*a+3)%nv, (4*a+7)%nv, (4*a+6)%nv],
      [(4*a+3)%nv, (4*a+0)%nv, (4*a+4)%nv, (4*a+7)%nv]]];
    polyhedron(vertices, indices);

Without the `&` operator, the two arguments to polyhedron would need to be flattened (one level of list containment removed) using an auxiliary function:

    function flatten(list) = [ for (i = list, v = i) v ];
    polyhedron(flatten(vertices), flatten(indices));

### In a Module Call
The `&` operator can be used to unwrap a group of shapes
into a sequence of separate shape arguments,
within the outer argument list of a module call.

This needs further explanation, so I'll define my terminology and give examples showing why this is useful.

#### Syntax of a Module Call
#### Groups vs Shapes
#### Implicit Union
#### Examples

***
`intersection` is a module that takes a list of shapes as an argument
list, and returns a shape.
  intersection()
  {
     shape1;
     shape2;
     shape3;
  }
The result is the intersection of all of the shapes in the argument
list. If the argument list consists of just a single shape, then the
result is that shape: no intersecting happens.

Some shape expressions return a list of shapes (internally, this is
called a 'group'). Here are two examples:
      for (i=[0:9]) translate([i,i,i]) cube(2);
returns a list or group containing 10 shapes.
  children([0:$children-1]);
returns a list or group containing $children shapes.

If a shape-list (or group) expression is passed as an argument to a
module, then it is passed as a single argument, which is implicitly
unioned. For example,
   intersection()
   {
      for (i=[0:9]) translate([i,i,i]) cube(2);
      sphere(10);
   }
intersections the (union of the) shapes returned by the for loop with
the sphere, and
   intersection()
   {
      children([0:$children-1]);
      sphere(10);
   }
returns the intersection of the (union of the) children with the sphere.

Sometimes, you want to take a shape-list (or group), and 'unwrap' it,
so that each element is presented as a separate argument to the module
that you are calling. But there is no way to do this in OpenSCAD right
now.

If we were to change the semantics so that shape-lists are
automatically unwrapped, then we would break backward compatibility,
because the perfectly legal example programs shown above would stop
working.

In other programming languages, this problem is solved using a special
operator, which unwraps a list expression into a sequence of arguments
that are passed to a function. In Ruby and Python, this operator is
called `*` and sometimes pronounced 'splat'. Say that a = [1,2,3].
Then
   f(*a)
is equivalent to writing
   f(1,2,3)
In other languages (C++, Scheme and others), the operator is called
'...' and pronounced 'ellipsis', and it's a postfix operator, not a
prefix operator. It's written like this:
   f(a...)

I would like to introduce an 'unwrap' operator into OpenSCAD. I'm not
quite sure what syntax to use. The prefix '*' operator already means
'ignore' when applied to a geometry expression in OpenSCAD, and a
postfix '...' operator would be hard to see when applied to a large
'for' loop within a geometry expression. I'd like to use a prefix
operator, but we'll have to make it look different than in other
languages.

For the sake of discussion, let's provisionally call this operator
'unwrap'. To solve Hagen's problem, we'd use:
  module _intersection()
    intersection()
      unwrap children([0:$children-1]);

Once we have an unwrap operator, we no longer need the
intersection_for operation. You'll be able to write
  intersection()
     unwrap for(i = [0:9]) translate([i,i,i]) cube(2);
instead.

### Comparision to Other Languages
In Python and Ruby, the unwrap operator is called `*`. But I am suggesting `&` instead, because `*` doesn't work in the context of a statement returning a shape. In that context, `*` already has the pre-existing meaning of "ignore the shape".

In Javascript, the `arguments` keyword returns a list of all arguments passed to a function. This mechanism could be used in OpenSCAD, but it would cause a problem.

Why? Well, I'm working on a plan to fix the problem
where OpenSCAD fails to give error messages if you pass the wrong
arguments to a function or module. For example, if you call
`cube(1,2,3)` then you should get an error complaining that you passed
too many arguments to `cube`. When you see the error message, you'll
realize your mistake and change your code to `cube([1,2,3])`.

In order to make it possible to report errors when calling a user
defined function (too many arguments, or too few arguments), we will
compare the actual arguments that are passed to the function's formal
parameter list, and if there is a mismatch, then we report an error.

But if the language has an `arguments` keyword like in Javascript,
then this strategy will not work, because the formal parameter list
won't provide accurate information about the minimum and maximum
number of positional arguments. The only way to know what a legal
argument list looks like is by reading the code and seeing how
`arguments` is used by the code. It will then be much more difficult to
automatically report errors for mismatched function argument lists.

So, even though the Python/Ruby solution might seem slightly more
complicated for the authors of library functions, it will lead to a
better experience for casual users who are using the library
functions, because they will get better error messages if they pass
the wrong number of arguments to a function.
