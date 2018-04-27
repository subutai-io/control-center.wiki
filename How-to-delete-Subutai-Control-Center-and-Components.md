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
* ```sudo rm -rf /Applications/SubutaiP2P.app```
# Windows SOS
## Control Center
* Delete from Control Panel
## P2P
* ```sc stop "Subutai p2p"```
* Delete from Control Panel
## VirtualBox
* stop all your VMs running in VirtuaBox
* ```wget -O vb_uninstaller https://cdn.subutai.io:8338/kurjun/rest/raw/download?name=VirtualBox_Uninstall.tool```
* ```chmod +x vb_uninstaller```
* ```./vb_uninstaller```