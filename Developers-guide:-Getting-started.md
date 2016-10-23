## Getting started

Download SubutaiTray source tree. 

### Windows
1. Download and install QT SDK. [instruction](http://doc.qt.io/qt-5/windows-support.html). It's not recommended to use mingw because we use a lot of COM components.  
1. Add QT/bin to PATH. QT/bin here is folder containing qmake.exe, moc.exe etc.
1. Add git to PATH too. 
1. Download OpenSSL libraries (libeay32.dll and ssleay32.dll are required).
1. Launch command line, go to source directory and run `build_win.bat "path_to libeay32.dll and ssleay32.dll"`
1. After successful build executable should be located in `src_dir\subutai_tray_bin` . 

### Mac OSX
1. Download and install QT SDK. [instruction](http://doc.qt.io/qt-5/osx.html)
1. Modify PATH like this : `export PATH=path_to_qmake_bin:$PATH` (from terminal)
1. Run `./build_mac.sh`
1. After successful build executable should be located in `src_dir\subutai_tray_bin\SubutaiTray.app`

### Linux
1. You need to create static version of qt libraries. 
2. Download qt sdk sources.
3. Run something like: ```
cd path_to_qt_sources
./configure -static -prefix /path/to/Qt <other parameters>
make
``` You can find more information in `path_to_qt_sources\README` and [here](http://doc.qt.io/qt-5/linux-deployment.html).
4. Modify PATH like this : `export PATH=path_to_static_qt_bin:$PATH`
5. Run `./build_linux.sh`
6. After successful build executabble should be located in `src_dir\subutai_tray_bin`.    