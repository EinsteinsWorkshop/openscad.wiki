# OpenGL framework

The current rendering infrastructure is scattered around with various bits partially belonging to external packages (CGAL, OpenCSG). Also, we're currently using immediate-mode OpenGL in some places. This is suspected to degrade rendering performance of large models. We should rewrite this code, preferably by implementing or using an existing rendering/scenegraph framework. A subgoal of this is to make sure that we're compatible with GLES2, which is important both in terms of WebGL, and because OpenGL drivers on ARM platforms tend to be GLES2-only.

Difficulty: Must know OpenGL and C++, should like to refactor code (but we could split tasks by core developers doing refactoring in parallel)

Further functionality which could be enabled by this:

* GUI object inspection (e.g. highlight bbox, size of imported STLs)
* Pick object in 3D window and highlighting in the code
* Pick object in the code and highlight in the 3D window
