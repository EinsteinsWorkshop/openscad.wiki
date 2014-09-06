# Thingiverse Customizer and Sculpteo customizer support

Both the Thingiverse Customizer and the customizer on sculpteo.com uses OpenSCAD to provide customization front-ends to customers. They do this by adding comments to the OpenSCAD file describing parameters, and automatically generate web GUIs for editing the model parameters.

We want two things:
* An official way of specifying these parameters (could be based on one or both of the existing approaches)
* Write a dynamic GUI in OpenSCAD giving an equivalent GUI to the two existing solutions (this could be done in Qt-JavaScript, or pure html using a web view)

Note that Thingiverse Customizer is probably based on CloudSCAD (https://github.com/tbuser/cloudscad), so we can take some ideas from there.

Difficulty: Easy-to-Medium. Qt-knowledge is a plus.

