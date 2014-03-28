This is a list of ideas for relatively stand-alone development tasks which would be possible to tackle for new developers.

See also [[Ideas:-GSoC-2014]]

# Asynchronous calculation

Sometimes, it's important to be able to prove near instantaneous previews, while rendering heavier components in the background. We want support for using placeholder objects which are successively replaced by real objects as they finish rendering.

Difficulty: Relatively hard. Might require a fair bit of refactoring. Rendering would be done off-screen. Threading might be an issue.

# Improve STL import

OpenSCAD fails on border-case STL models. This is typically caused by things like co-incident vertices caused by floating point inaccuracy. To improve this, this is the suggested path:
* Refactor the internal mesh representation (core developer task)
* Write some simple mesh-repair methods; e.g. co-indicent vertex removal (look at e.g. MeshLab for typical operators, as well as implementation hints)
* Look at opportunities for implementing surface optimization techniques (e.g. null-decimation)
* Extend the mesh representation as needed

Difficulty: Medium, but could be relatively isolated once the refactoring is in place

# Interactive Editor

An often requested feature on the Mailing-List is to allow more interaction in the text editor. One example is to change number literals while the cursor is positioned at the number.

Keyboard:
Command-Up/Down key +1 / -1
Command-Shift-Up/Down key +0.1 / -0.1

Mouse (quote from the post):
"For example if I had a literal of 1.02 and the cursor was between the 0 and the 2, pushing the mouse wheel should increment the literal in 0.1 increments. The mouse wheel would normally scroll the text so perhaps this functionality should be via a keyboard modifier (alt?)."
