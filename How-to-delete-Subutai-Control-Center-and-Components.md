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
## VirtualBox
1. Download [uninstall script](https://cdn.subutai.io:8338/kurjun/rest/raw/download?name=VirtualBox_Uninstall.tool)
2. Open Terminal and run following commands
```bash
# path_to_script probably is ~/Downloads/
cd /path_to_script/
# load_kernel_extensions_manual is script name you downloaded
chmod +x ./VirtualBox_Uninstall.tool
# run script with sudo
sudo ./VirtualBox_Uninstall.tool
```
# Windows SOS
## Control Center
* Delete from Control Panel
## P2P
* ```sc stop "Subutai p2p"```
* Delete from Control Panel