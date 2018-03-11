## Getting started

Download installer from [this page](https://subutai.io/getting-started.html) and install subutai system on your computer. After this you will be able to launch Subutai tray application. 

### Linux installation
Linux installation could be little bit complicated for not experienced linux user. Next steps describe this process for ubuntu :     

1. Download deb packages from [this page](https://subutai.io/getting-started.html). There is menu item in linux section.
2. Launch `sudo dpkg -i p2p.deb` .
3. Launch `sudo dpkg -i tray.deb` . 
4. After installation complete you will be able to launch tray application by this command : `SubutaiTray`

### Authorization

Each time (except conditions described below) tray application starts with login window. 

![login1](https://cloud.githubusercontent.com/assets/10253241/19672051/3a7f75b8-9a95-11e6-8ecc-306cab18f052.png)

Login here is your HUB login. 
Password - your password.
Show password when type works like this : 

![login2](https://cloud.githubusercontent.com/assets/10253241/19672100/a0b24928-9a95-11e6-8236-5343bf8ff94a.png)

Remember me : if checked then tray will start without this login dialog and with current user.
Below this checkbox you can see "Register" link. It redirects to HUB registration page.

If something goes wrong you will see special messages like these (it's not complete list of possible messages): 

![login3](https://cloud.githubusercontent.com/assets/10253241/19672170/054fdca6-9a96-11e6-8995-62c22f300f78.png)

![login4](https://cloud.githubusercontent.com/assets/10253241/19672171/056f49c4-9a96-11e6-89f0-bdb9f2f1cee8.png)

After successful log in you should see application's tray icon. 
![tray0](https://cloud.githubusercontent.com/assets/10253241/19672677/8fa9839e-9a9a-11e6-8314-5448c51cc9b4.png)

### Main menu

In main menu you can see your current balance, generate and upload SSH keys for your environments, launch HUB page and SubutaiSocial console, see your environments and container, manage your virtual machines and update system components (on "About" page). 

Main menu :   
![tray1](https://cloud.githubusercontent.com/assets/10253241/19672562/8b613968-9a99-11e6-89fc-c33bd3d7aa84.png)

Launch sub menu :   
![tray2](https://cloud.githubusercontent.com/assets/10253241/19672561/8b60d414-9a99-11e6-9ee5-0236f6021d40.png)

Environments sub menu :   
![tray3](https://cloud.githubusercontent.com/assets/10253241/19672563/8b6168ca-9a99-11e6-8a9d-eab28cd9d40a.png)

VM management sub menu :    
![tray4](https://cloud.githubusercontent.com/assets/10253241/19672564/8b61d238-9a99-11e6-8025-7e432faf1c80.png)

### Generate SSH key

This dialog allows you to create new (or see your current) SSH key. Also you can add current key to your environments and copy public part of key to clipboard. 

![image](https://cloud.githubusercontent.com/assets/10253241/19672553/7f562688-9a99-11e6-9877-281be75a831e.png)

### Settings 

This dialog allows you to change application behavior. It's recommended to use default values.    

![image](https://cloud.githubusercontent.com/assets/10253241/19672813/9f68f692-9a9b-11e6-9145-75f5df7e4967.png)

Refresh time : when something changes on HUB tray will display it after this time. 
Notification delay is time that user can see any tray notification.
Logs storage : folder where tray should store it's log files.
SSH-key storage : folder where tray should store generated SSH key pairs.
EZ-SSH user : this user will be used in ssh to container session.   

![image](https://cloud.githubusercontent.com/assets/10253241/19672803/894d3454-9a9b-11e6-9985-8154f8e09d66.png)

P2P command : full path to p2p executable or "p2p" (default value is "p2p". in this case p2p executable should be presented in system PATH variable).
SSH command : full path to ssh executable or "ssh". See comment above.    

![image](https://cloud.githubusercontent.com/assets/10253241/19673336/a572647e-9aa0-11e6-9280-5c31cf737882.png)

Here you can specify resource host that will be used by tray. Default value is "127.0.0.1" (localhost). 

![image](https://cloud.githubusercontent.com/assets/10253241/19673348/b9cc8a9e-9aa0-11e6-9dc3-79801c86095f.png)

Here you can specify check for update frequency for each component in tray.

### About

This window allows you to see versions of components. Also you can force update here. 
![image](https://cloud.githubusercontent.com/assets/10253241/19673548/a8204ce8-9aa2-11e6-954a-85775f6950e1.png)

