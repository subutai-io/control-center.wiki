## Hub
Every 20 seconds, tray gets the information about current user via REST API from hub.subut.ai. 
Following REST endpoints are used by SubutaiTray:
1. To get info about `Environments` - https://hub.subut.ai/rest/v1/tray/environments
2. To get info about `Peers` - https://hub.subut.ai/rest/v1/tray/my-peers

## P2P
Every 15 seconds, tray checks if environments of a user is connected to `swarm`, if it is connected, then it checks the status of each Peer. 

Following commands are used to check status:
1. To check if the environment is connected to `swarm`:
   * `p2p show` gives the list of swarms
   * if the list contains the environment, then it is connected to swarm
2. To check status of Containers in Environment:
   * `p2p show -hash some_hash -check resource_host_ip`

## Peers
Every 1 minutes, tray uses SSDP to find Resource hosts in local network
SSHing into Peer
###