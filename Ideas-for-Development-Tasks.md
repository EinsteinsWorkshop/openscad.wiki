This is a list of ideas for relatively stand-alone development tasks which would be possible to tackle for new developers.

# Test Framework Improvements

We have a black-box regression-testing framework in place. It includes ca. 700 tests, testing various output from a number of test drivers, including using the OpenSCAD binary itself as a test driver. Most of the tests actually render 3D models into images and do a fuzzy (ImageMagick) image compare to check for regressions. Some tests also look at text-representations of evaluated CSG trees to look for front-end regressions.

Since the test framework was retrofitted into OpenSCAD, there are a number of features not being tested.
This includes basic language features, function implementations, and probably some modules. In addition, we don't test the various export options, which could be fixed by exporting, re-importing and comparing with the same test results as the non-exported image tests.

A list is maintained at the bottom of https://github.com/openscad/openscad/blob/master/doc/TODO.txt

Difficulty: Easy to get started (no C++ needed), next level would include writing C++ test drivers, and then cmake/ctest/python to handle the test framework

# OpenGL framework

The current rendering infrastructure is scattered around with various bits partially belonging to external packages (CGAL, OpenCSG). Also, we're currently using immediate-mode OpenGL in some places. This is suspected to degrade rendering performance of large models. We should rewrite this code, preferably by implementing or using an existing rendering/scenegraph framework. A subgoal of this is to make sure that we're compatible with GLES2, which is important both in terms of WebGL, and because OpenGL drivers on ARM platforms tend to be GLES2-only.

Difficulty: Must know OpenGL and C++, should like to refactor code (but we could split tasks by core developers doing refactoring in parallel)

# Web front-end

Work towards separating the front-end and the back-end, to the point where their interfaces are reduced to exchanging evaluated CSG trees and resulting polygon meshes (or image snapshots). This gives us the opportunity to slowly move towards having a web-based UI, removing the need to maintain platform-specific front-end packages.

There are a number of projects out there which have partially implemented the language front-end in JavaScript, mostly under the MIT license, so a large part of this task is to pull together the best among them, structuring the code and hook it up to a unified testing framework.

The actual librarification of OpenSCAD is a heavier task, but I envision the core developers can tackle this while the work is being done on the front-end.

Difficulty: Could be almost pure web dev

# Language features

There are a number of language feature requests from the community. Many of these could be implemented as isolated features with their own test cases, while some require internal refactoring.
Examples:
* Line segments
* Vector operations (e.g. append)
* Text
* inset/outset

Difficulty: Core task, needs some experience with OpenSCAD internals

# SVG import/export
Today we support DXF import/export for 2D data. SVG is a much more widely used format for this. While exporting is trivial, importing needs to be robust and well tested.

Difficulty: Pretty straight-forward. The interface would be providing line segments to an internal 2D polygon class

# Persistant caching
OpenSCAD caches intermediate results in memory (polygon meshes and CGAL objects). The cache keys are hashes on the evaluated CSG trees themselves. We'd like to implement a file-based cache which is persistant over time, as well as having the potential of being shared between users (by making it available online).

Difficulty: Medium. Caches are relatively well handled internally, so a similar interface could be used.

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

# Thingiverse Customizer and Sculpteo customizer support

Both the Thingiverse Customizer and the customizer on sculpteo.com uses OpenSCAD to provide customization front-ends to customers. They do this by adding comments to the OpenSCAD file describing parameters, and automatically generate web GUI's for editing the model parameters.

We want two things:
* An official way of specifying these parameters (could be based on one or both of the existing approaches)
* Write a dynamic GUI in OpenSCAD giving an equivalent GUI to the two existing solutions (this could be done in Qt-JavaScript, or pure html using a web view)

Difficulty: Easy-to-Medium. Qt-knowledge is a plus.

# Issues

There are a lot of open issues with very varying difficulty and time needed to solve.
It would be very helpful and also very educational to be an issue handler.

Suggesions:
* Device a scheme to categorize issues making it easier to choose tasks.
* Handle incoming issues and communicate with reporters to be able to categorize issues to the point where it's possible to fix it without further communication.
* Select issues with suitable difficulties and fix them.

Once issues reported by users are being fixed, we can push out snapshot binaries daily, to provide users with the opportunity to test and give feedback on fixes. This would be a very nice positive feedback loop for students.

Difficulty: Easy to get started, can scale to any difficulty as wanted


