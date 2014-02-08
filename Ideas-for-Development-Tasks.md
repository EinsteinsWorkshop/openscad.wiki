This is a list of ideas for relatively stand-alone development tasks which would be possible to tackle for new developers.

See also [[Ideas:-GSoC-2014]]

# Asynchronous calculation

Sometimes, it's important to be able to prove near instantaneous previews, while rendering heavier components in the background. We want support for using placeholder objects which are successively replaced by real objects as they finish rendering.

Difficulty: Relatively hard. Might require a fair bit of refactoring. Rendering would be done off-screen. Threading might be an issue.

# User interface brushup

The user interface could need a general brush-up (it's written in Qt).
While at it, improvements could include
* Improve code editor (look for external components): indentation, improve syntax and error highlighting, find&replace
* Improve 3D interaction: better mouse interaction, render grids, better wireframe
* Add more GUI items to Preferences
* Rework menus (they're a bit messy)

Difficulty: Easy - especially if there is already Qt experience.


# Improve DXF import

We're importing DXF manually and don't support things like curves/splines.
To remedy this, we should replace the DXF imported by e.g. DxfLib from RibbonSoft.
This will require some internal refactoring requiring a lot of knowledge of the internals, but this will be handled by core developers.

Difficulty: Pretty easy, similar to SVG

# Improve STL import

OpenSCAD fails on border-case STL models. This is typically caused by things like co-incident vertices caused by floating point inaccuracy. To improve this, this is the suggested path:
* Refactor the internal mesh representation (core developer task)
* Write some simple mesh-repair methods; e.g. co-indicent vertex removal (look at e.g. MeshLab for typical operators, as well as implementation hints)
* Look at opportunities for implementing surface optimization techniques (e.g. null-decimation)
* Extend the mesh representation as needed

Difficulty: Medium, but could be relatively isolated once the refactoring is in place


