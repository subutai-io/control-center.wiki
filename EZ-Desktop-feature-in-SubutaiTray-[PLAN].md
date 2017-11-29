SubutaiTray has 4 major implementations to provide this feature:

1. Installer with x2goclient package, which is installed automatically with SubutaiTray.
2. Provide websocket API for E2E plugin, so that user is able to use EZ-Desktop function from `hub`
3. Enable EZ-Desktop button if current container has this feature (Note: Need REST API from hub)
4. When users use EZ-Desktop feature (by clicking tray button or clicking button from hub), 
   * SubutaiTray should run x2goclient session 
   * SubutaiTray should pop up a dialog with parameters and instructions for users to use x2goclient session (parameters are given from hub)

