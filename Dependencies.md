In order to get openscad to play nicely with emscripten, we'll need to first get the dependencies in order.


Package | Version for OpenSCAD | Version for OpenSCAD-asm.js | More info
--------|----------------------|-----------------------------|------------
Qt4 | (4.4 - 5.3) | ? |
QScintilla2 | (2.7) | ? |
CGAL | (3.6 - 4.4) | ? |
GMP | (5.x) | ? | Maybe use https://github.com/EinsteinsWorkshop/gmp.js
MPFR | (3.x) | ? |
cmake | (2.8, required by CGAL and the test framework) | ? |
boost | (1.35 - 1.55) | ? |
OpenCSG | (1.3.2 ->) | ? |
GLEW | (1.5.4 ->) | ? |
Eigen | (3.x) | ? |
glib2 | (2.x) | ? |
fontconfig | (2.10) | ? |
freetype2 | (2.4) | |
harfbuzz | (0.9.19) | |
GCC C++ Compiler | (4.2 ->) | |
Bison | (2.4) | |
Flex | (2.5.35) | |
pkg-config | (0.26) | |


