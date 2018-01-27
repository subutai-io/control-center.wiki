### Why we need it?
Sometimes, a user needs to transfer some files to the container to use them later inside container. 

### How it will look like?

### The best and easiest ways that I can think of
 * Call Wrap the `scp` command
   * Pros: Easy to implement, need only UI 
   * Cons: Lack of feedback from commands  
 * Use opensource libraries:
   * https://github.com/lvklabs/QSsh  
   * Pros: All is implemented
   * Cons: Hard to debug and support someone else code
  * Use libssh2 to scp files. Examples:
   * https://www.libssh2.org/examples/scp_write.html
   * https://www.libssh2.org/examples/sftp_mkdir.html
   * Pros: Tray already has libssh2 [for updating `rh` and `rhm` in Peers]
   * Cons: Seems, it is buggy and hard to implement 
 
