Four major changes are required to enable the SubutaiTray with this new feature:

1. It **MUST** package and install the x2goclient package.
2. The E2E plugin Web Socket API needs a command message added to send the tray instructions to launch the EZ-Desktop client from web interfaces: the Subutai Hub and the Subutai Console UI.
3. The Hub and Console UI's **MUST** detect desktop containers and enable the EZ-Desktop button (`Desktop` label)
4. We need additional REST API's to be provided by the Hub - WHAT ARE THEY ? DEFINE THEM PLEASE
5. When users select `Desktop` instead of `ssh`, (by clicking tray button or clicking button from hub and the console):
   * The SubutaiTray should execute the x2goclient with the proper parameters to establish a desktop session 
   * The SubutaiTray should pop up a dialog with parameters and instructions for users to use x2goclient session (parameters are given from hub) WHY? CAN'T IT JUST GO IN - keep it simple stupid for users as much as possible.

General Rules to Follow
-----------------------

Make most common cases require the least input or configuration. Don't confuse users. Special functions that are least used should only require configuration.

