## Install build-depends for any package:
* sudo apt-get build-dep qt5-default
* sudo apt-get install libxcb-xinerama0-dev 
## Getting the source code

* First clone the top-level Qt 5 git repository:

$ git clone https://code.qt.io/qt/qt5.git

* Then check out the target branch

$ cd qt5
$ git checkout 5.10

* Getting the submodule source code

$ cd qt5
$ perl init-repository

* Install qt libraries staticaly using script

<a href=https://wiki.qt.io/Building_Qt_5_from_Git> reference </a>