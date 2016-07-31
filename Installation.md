# How to install

## How to get linbound

As of today, no releases have been produced, so the code is on the repository. Simply clone the git repository. 

The code is being developed with eclipse CDT under Linux, but is meant to be as cross-platform as possible. In order to compile it, you will have to use eclipse on a Linux environment and import the files as an existing project. The paths to media files (images or sounds) are **absolute and hard-coded** so you may experience errors at compile time unless you fix them.

You will also find a configure script, which may work (or not) but is definitely not complete. I did not test this autotools-based system before committing, so do not be surprised if it gives you many errors or just crashes on you. Pull requests or issues on this are welcome, you can also point me to a more friendly build system (CMake?).  

## How to translate

The game contains some text, which has been made translatable thanks to the gettext system. I have been unable to commit the .pot template file to Git so far; instructions on how to generate it and use it for translation can be found for example at http://oriya.sarovar.org/docs/gettext/memo.html .