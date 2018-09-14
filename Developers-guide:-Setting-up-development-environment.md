1. [Windows](https://github.com/subutai-io/control-center/wiki/Developers-guide:-Setting-up-development-environment#windows) <br>
	1.1. [Install Microsoft Visual Studio](https://github.com/subutai-io/control-center/wiki/Developers-guide:-Setting-up-development-environment#install-microsoft-visual-studio) <br>
	1.2. [Install Qt](https://github.com/subutai-io/control-center/wiki/Developers-guide:-Setting-up-development-environment#install-qt) <br>
	1.3. [Install Git](https://github.com/subutai-io/control-center/wiki/Developers-guide:-Setting-up-development-environment#install-git) <br>
	1.4. [Required Libraries](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#required-libraries-)
2. [Linux (Ubuntu)](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#linux-ubuntu) <br>
	2.1. [Install Qt](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#install-qt-1) <br>
	2.2. [Install Git](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#install-git-1) <br>
	2.3. [Install libssh](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#install-libssh) <br>
3. [MacOS](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#macos) <br>
	3.1. [Install Xcode](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#install-xcode) <br>
	3.2. [Install Qt](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#install-qt-2) <br>
	3.3. [Install Git](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#install-git-2) <br>
	3.4. [Install libssh](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#install-libssh-1) <br>
3. [Cloning Control Center repository](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#cloning-control-center-repository) <br>

## Windows

### Install Microsoft Visual Studio

Get online installer [here](https://visualstudio.microsoft.com/ru/vs/features/cplusplus/)

When installing, in Worklads tab, check marks: <br>
1. Windows <br>
	1.1. Universal Windows Platform development  <br>
	1.2. .NET Desktop development <br>
	1.3. Desktop development with C++ <br>

In Summary field, marks should be on these items: <br>
1. Universal Windows Platform development	 <br>
	1.1. Blend for Visual Studio <br>
	1.2. .NET Native and .NET Standard <br>
	1.3. NuGet package manager <br>
	1.4. Universal Windows Platform tools <br>
	1.5. Windows 10 SDK (10.0.17134.0) <br>
	1.6. Graphics debugger and GPU profiler for DirectX <br>

2. .NET desktop development <br>
	2.1. .NET desktop development tools <br>
	2.2. .NET Framework 4.6.1 development tools <br>
	2.3. C# and Visual Basic <br>
	2.4. Blend for Visual Studio <br>
	2.5. .NET profiling tools <br>
	2.6. Just-In-Time debugger <br>

3. Desktop development with C++ <br>
	3.1. Visual C++ core desktop features <br>
	3.2. Just-In-Time debugger <br>
	3.3. VC++ 2017 version 15.7 v14.14 latest v141 tools <br>
	3.4. C++ profiling tools <br>
	3.5. Windows 10 SDK (10.0.17134.0) <br>
	3.6. Visual C++ tools for CMake <br>
	3.7. Visual C++ ATL for x86 and x64 <br>
	3.8. Test Adapter for Boost.Test <br>
	3.9. Test Adapter for Google Test <br>

### install Qt

Get online installer [here](https://www.qt.io/download-qt-installer?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5).

In `Select Component` step check these components: <br>
In Qt: <br>
1. Qt 5.10.0 <br>
	1.1. MSVC 2015 32-bit <br>
	1.2. MSVC 2015 64-bit <br>
	1.3. MSVC 2017 64-bit <br>
	1.4. Sources <br>
	1.5. Qt Charts <br>
	1.6. Qt WebEngine <br>
	1.7. Qt Network Authorization <br>
	1.8. Qt Remote Objects (TP) <br>
	1.9. Qt WebGL Streaming Plugin (TP) <br>
	1.10. Qt Script (Deprecated) <br>
2. Tools  <br>
	2.1. Qt Creator 4.6.1 CDB Debugger Support <br>
	2.2. Qt Installer Framework 3.0 <br>

### Install Git

Get installer [here](https://gitforwindows.org/) <br>

Check if PATH variable contains git directory:

1. Open Command Prompt <br>
2. run `echo %PATH%` command <br>
3. check if PATH contains `..\Git\cmd` directory <br>
	3.1. if it doesn't contain, press `Win+S` to open search <br>
	3.2. type in `Edit the system environment variables`, press `Enter` <br>
	3.3. press `Environment Variables...` <br>
	3.4. in `System variables` panel double click on `Path` variable. <br>
	3.5. Press `New` then, add `..\installedDirectory\Git\cmd` (default directory is `C:\Program Files\Git\cmd`) <br>
	3.6. Press `OK` and close these windows. <br>

### Required Libraries <br>

After [Cloning Control Center repository](https://github.com/subutai-io/control-center/wiki/Developers-guide%3A-Setting-up-development-environment#cloning-control-center-repository) step, there is one more thing to do - CC requires [these](https://www.dropbox.com/sh/tuhkw72ztrxhdgg/AAA36gUk5LyrQnvfEEPDwIeFa?dl=0) libraries. Extract these three libraries to `control-center\libssh2\lib\win32` directory. <br>

## Linux (Ubuntu)

### install Qt

Get online installer [here](https://www.qt.io/download-qt-installer?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5).

If it is not installing (.run file), try this: 

1. open terminal in directory of 'qt-unified-linux-x64-3.0.4-online.run' (versions may vary) file. <br>
2. run this command: `chmod +x qt-unified-linux-x64-3.0.4-online.run`. <br>
3. run installer by double-clicking on it. <br>

In `Select Component` step check these components: <br>
In Qt: <br>
1. Qt 5.10.0 <br>
	1.1. Desktop gcc 64-bit <br>
	1.2. Sources <br>
	1.3. Qt Charts <br>
	1.4. Qt WebEngine <br>
	1.5. Qt Network Authorization <br>
	1.6. Qt Remote Objects (TP) <br>
	1.7. Qt WebGL Streaming Plugin (TP) <br>
	1.8. Qt Script (Deprecated) <br>
2. Tools  <br>
	2.1. Qt Installer Framework 3.0 <br>

Also install these components: <br>
1. generic font configuration library - runtime <br>
	1.1. run this command in terminal: `sudo apt-get install libfontconfig1` <br>
2. OpenGL libraries <br>
	1.1. run this command in terminal: `sudo apt-get install mesa-common-dev` <br>
	1.2. run this command in terminal: `sudo apt-get install libglu1-mesa-dev -y` <br>

If you face troubles, please read [this wiki](https://wiki.qt.io/Install_Qt_5_on_Ubuntu). <br>

### Install Git

1. just run these commands in terminal: <br>
	1.1. `sudo apt-get update` <br>
	1.2. `sudo apt-get upgrade` <br>
	1.3. `sudo apt-get install git` <br>

### Install libssh

1. just run these commands in terminal: <br>
	1.1. `sudo apt-get install libssh2-1-dev` <br>
	1.2. `sudo apt-get install libssh-dev` <br>

## MacOS

### install Xcode

You can install it from App Store. Simply open App Store, search for Xcode and install it. If you are facing compatibility problems (old version of Mac etc.), find older version of Xcode [here](https://developer.apple.com/download/more/). <br>

### install Qt

Get online installer [here](https://www.qt.io/download-qt-installer?hsCtaTracking=9f6a2170-a938-42df-a8e2-a9f0b1d6cdce%7C6cb0de4f-9bb5-4778-ab02-bfb62735f3e5). <br>

In `Select Component` step check these components: <br>
In Qt: <br>
1. Qt 5.9.0 or higher version <br>
	1.1. macOS <br>
	1.2. Sources <br>
	1.3. Qt Charts <br>
	1.4. Qt WebEngine <br>
	1.5. Qt Network Authorization <br>
	1.6. Qt Remote Objects (TP) <br>
	1.7. Qt WebGL Streaming Plugin (TP) <br>
	1.8. Qt Script (Deprecated) <br>
2. Tools  <br>
	2.1. Qt Creator 4.6.1 <br>
	2.2. Qt Installer Framework 3.0 <br>

### Install Git

Get installer [here](https://sourceforge.net/projects/git-osx-installer/files/git-2.17.1-intel-universal-mavericks.dmg/download?use_mirror=autoselect)

### Install libssh

1. just run this command in terminal: <br>
	1.1. `brew install libssh2` <br>

## Cloning Control Center repository

1. Go to [profile settings](https://github.com/settings/profile) <br>
2. Go to SSH and GPG keys <br>
3. Add New SSH key <br>
	3.1. [Adding SSH keys](https://help.github.com/articles/connecting-to-github-with-ssh/) <br>
4. Download <br>
	4.1. Go to [CC github page](https://github.com/subutai-io/control-center) <br>
	4.2. Press `Clone or download` <br>
	4.3. Press `Use SSH` <br>
	4.4. Copy the SSH address <br>
	4.5. Run this command in terminal/cmd: `git clone 'paste SSH address from step 4.4 here, without quotes'` <br>
