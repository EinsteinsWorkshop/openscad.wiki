Welcome to the OpenSCAD wiki!
This is work in progress. Click the [Pages](_pages) tab to see all pages.

# Overview

* [[Development HOWTO]]
* [[Ideas for Development Tasks]]
* Suggestion: [[OpenSCAD Enhancement Proposals]]

TODO: We should create a page where we list ideas for larger development tasks. Each task should eventually get its own page, perhaps linked to a github issue. The tasks could be promoted into the suggested [[OpenSCAD Enhancement Proposals]] when/if they mature to that point.

TODO: We should also create a development support wiki, discussing how to get started setting up a development environment on the various platforms, as well as ideas how to get started as a new developer.

# New Language Features

## Basic language features
### [[List and Array operations]]

### Multi-color support (for 3D printing)

* Make it easy to model and export multi-color designs.
* Evaluate and export all colors in one operation
* Export as XMF, obj, or some way of packing STL (look at how 3D slicer SW handles this)
* Introduce a new module for specifying this (```material```?)
* Make it possible to create multi-color models without having to create separate, explicit, separate geometries. This could be difficult - needs examples!

## Geometry features
### Line and point geometries
### Text primitives
### Polygon/polyhedron offset

# New functionality

## SVG import/export
Today we support DXF import/export for 2D data. SVG is a much more widely used format for this. While exporting is trivial, importing needs to be robust and well tested.

Difficulty: Pretty straight-forward. The interface would be providing line segments to an internal 2D polygon class
## AMF export
## OBJ import/export

# New GUI Features

## [[GUI Feedback Loop Helpers]]

# Infrastructure/Refactoring opportunities

## OpenGL framework

The current rendering infrastructure is scattered around with various bits partially belonging to external packages (CGAL, OpenCSG). Also, we're currently using immediate-mode OpenGL in some places. This is suspected to degrade rendering performance of large models. We should rewrite this code, preferably by implementing or using an existing rendering/scenegraph framework. A subgoal of this is to make sure that we're compatible with GLES2, which is important both in terms of WebGL, and because OpenGL drivers on ARM platforms tend to be GLES2-only.

Functionality which can be based on this:
* GUI object inspection (e.g. highlight bbox, size of imported STLs)
* GUI object picking and highlighting in code

Difficulty: Must know OpenGL and C++, should like to refactor code (but we could split tasks by core developers doing refactoring in parallel)