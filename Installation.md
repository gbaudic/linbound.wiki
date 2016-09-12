# How to install

## How to get linbound

As of today, no releases have been produced, so the code is on the repository. Simply clone the git repository. 

The code is being developed with eclipse CDT under Linux, but is meant to be as cross-platform as possible. In order to compile it, you will have to use eclipse on a Linux environment and import the files as an existing project. The paths to media files (images or sounds) are **hard-coded** so you may experience errors at compile time unless you fix them. Errors at runtime are also likely if the software is not launched from the place it expects to be. 

You will also find a configure script, which may work (or not) but is definitely not complete. I did not test this autotools-based system before committing, so do not be surprised if it gives you many errors or just crashes on you. Pull requests or issues on this are welcome, you can also point me to a more friendly build system (CMake?).  

## How to compile

Please refer to the page [[Libraries|Libraries]] for a list of required dependencies. As usual, you will require the development packets (suffixed devel or dev depending on your distribution). The case of [guisan](https://github.com/kallisti5/guisan) is a little bit more special though, because it is not checked by configure. The eclipse project file assumes that the static library and the headers files have been installed (copied) at a place where g++ can find them without specifying extra options. 

## How to translate

The game contains some text, which has been made translatable thanks to the gettext system. Please feel free to contribute a translation; instructions for dealing with gettext can be found for example at https://www.lrde.epita.fr/~adl/autotools.html .