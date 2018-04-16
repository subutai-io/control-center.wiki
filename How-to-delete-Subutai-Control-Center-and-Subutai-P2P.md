# Linux OS
## Control Center
* ```sudo apt-get remove subutai-control-center```
* ```sudo rm /opt/subutai/bin/subutai*; rm /opt/subutai/bin/Subutai*```
## P2P
* ```sudo apt-get remove subutai-p2p```
* ```sudo rm /opt/subutai/bin/p2p```
# MacOS
## Control Center
* ```sudo rm -rf /Applications/SubutaiControlCenter.app```
## P2P
* ```launchctl unload /Library/LaunchDaemons/io.subutai.p2p.daemon.plist```
* ```sudo rm -rf $(which p2p)```
* ```sudo rm -rf /usr/local/share/subutai```
# Windows SOS
## Control Center
* Delete from Control Panel
## P2P
* ```sc stop "Subutai p2p"```
* Delete from Control Panel