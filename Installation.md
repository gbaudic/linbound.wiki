# How to install

## How to get linbound

As of today, no releases have been produced, so the code is on the repository. Simply clone the git repository. 

The code is being developed with eclipse CDT under Linux and with Linux as primary target, but is meant to be as cross-platform as possible. In order to compile it, simply use the autotools-based system provided. I did not commit the configure script, so you will first have to install the autotools and type `autoreconf` from the project folder to generate it. Then, execute the well-known sequence `./configure ; make` (make install is not complete at the moment, it does not copy the resources yet).  
Alternatively, you can simply import the cloned repository as an existing project into eclipse, and compile it from there. Errors at runtime are likely if the software is not launched from the place it expects to be. 

## How to compile

Please refer to the page [[Libraries|Libraries]] for a list of required dependencies. As usual, you will require the development packets (suffixed devel or dev depending on your distribution). The case of [guisan](https://github.com/kallisti5/guisan) is a little bit more special though. The eclipse project file assumes that the static library and the header files have been installed (copied) at a place where g++ can find them without specifying extra options. The configure script uses pkg-config to check for the library presence, so make sure that in addition to the static libary and the header files, the `guisan.pc` file can also be found by pkg-config. 

## How to translate

The game contains some text, which has been made translatable thanks to the gettext system. Please feel free to contribute a translation; instructions for dealing with gettext can be found for example at https://www.lrde.epita.fr/~adl/autotools.html .