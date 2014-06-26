Highest Prio on top

Task                             | Comments |
---------------------------------|----------|
Error indicators                 | Most important part from usability viewpoint
Syntax highlighting or C++ lexer | Improves usablility a lot, good support in QScintilla, it should be possible to modify an existing lexer with the OpenSCAD syntax
Editor background color          | Goes along with highlighting and is needed for color schemes too
Line Number at left margin       | Implemented, but needs some work to make the full line number visible, currently only the last digit is shown
Current line background color    |
Auto code completion             |
Matching brace selection         |
Text indentation                 |
Key bindings                     | e.g. emacs style, vi style?

Issues / Things to check
* https://github.com/openscad/openscad/issues/799 (just as reminder to close the issue)
* https://github.com/openscad/openscad/issues/801

What we could make configurable later, for now we use fixed value mentioned in parenthesis
* Show line numbers (enabled)
* Line wrap style (word)
* Display wrap marker (end of line)

Additional ideas (e.g. from the Mailing list)
* Support tabbed editing.
* If a compile error is detected in an included library file, then open the library file in a tab, and highlight the line containing the error.