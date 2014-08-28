We're using Fontconfig to manage system, builtin and user fonts.
Due to the various ways of packaging OpenSCAD, this configuration is a bit complex, hence this page.

# Linux

We assume that there is a system fontconfig configuration and we'll use this (handled automatically by fontconfig). This is done for all types of installs.

## Builtin fonts

We install a fonts folder containing the builtin fonts (Liberation) as well as a corresponding config file (10-liberation.conf).

# Windows

We bundle a fontconfig library and a full configuration.
FIXME: Add system fonts

# Mac

**Binary build**
We bundle a fontconfig library and a full configuration.
Support for system fonts, MacPorts fonts and Homebrew fonts is handled by (05-osx-fonts.conf)

**MacPorts and Homebrew builds**
We rely on MacPorts/Homebrew's own fontconfig.
We install a fonts folder containing the builtin fonts (Liberation) as well as a corresponding config file (10-liberation.conf).

**Development build**
We rely on the local fontconfig installation.
We install a fonts folder containing the builtin fonts (Liberation) as well as a corresponding config file (10-liberation.conf). This fonts folder also contains system font config (05-osx-fonts.conf).

