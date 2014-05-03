This page is intended to collect ideas what to put into a longer Tutorial documentation (either as part of the User Manual or as separate document).

# Introduction

## The building blocks
### 3D Shapes
Show all possible shapes with examples for different parameters.
sphere() / cube() / cylinder() / polyhedron()
### 2D Shapes
Show all possible shapes with examples for different parameters.
circle() / square() / polygon()

## Combining shapes / CSG
Needs some ideas for simple objects to create
### Translation
### Difference
### Intersection

Example models:
* Cable hanger

## Extrude 2D into 3D
### Linear extrude
Example models:
* Tablecloth clip using 2d subsystem
* Cookie cutters using DXF import for outline

### Rotate extrude
Example models: ?

# Advanced examples

* construction of a gearbox

# Tips & Tricks
* Ranges include start & end so it does not match the usual for (a = 0;a < 10;a++) pattern
```
count = 6;
for (a = [0 : count]) {
	rotate([0, 90, 360 / (count + 1) * a]) {
		cylinder(r = 2, h = 40);
	}
}
```
* Auto-reload & compile

```
include <settings.scad>
cylinder(r = radius, h = height);
```
