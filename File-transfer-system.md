Some Ideas:
* What if we make this way: When user tries to open container, dialog appears. So for each container one dialog with file system appear and it includes some info about container.  See example above. When user selects some file the SEND field appears with the list of all containers that user wants to send the file. File Transfer process will work in background with some easy commands. And, I think, it would be easier to send file between containers.

* `mike [12:01 PM] 
First of all this is not a task for tray guys, but for sysnet. If they will be able to setup samba share over p2p, then we need to modify ezssh like so:
1. Disable ezssh button
2. Add button “Join swarm” that will simple connect you to existing swarm and not start anything like terminal or other apps.
3. When join swarm successful, ezssh becomes available
4. In tray a special setting should be available that allows you to share specific directory 
5. The same option should be available for remote hosts (containers) to share specific directories and not the whole filesystem
With this approach user will be able to use any file commander tool, including standard windows explorer or Finder on macOS to see exposed directories in network shares`

* looks like first and easy start will be just show ip:port, so user can scp or connect via his preferred app to transfer file to/from container
