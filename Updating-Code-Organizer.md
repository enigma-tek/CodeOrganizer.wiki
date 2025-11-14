### Updating Code Organizer

If you open the Code Organizer web page and there is a banner at the top of the page telling you that there is a new version available, go to the settings section and Update and you should see some information there. It will tell you to come here for instructions.

To update Code Organizer:

1. Use the shortcut on your desktop to stop the codeOrganizer service (or stop it in services)
2. Open a PowerShell Terminal as an Administrator
3. Change to the following directory (the update script must be run FROM this directory in a PS Terminal). "C:\Program Files\Enigma-Tek\codeOrg\bin\update"
4. Inside that folder run the updater.ps1 file (To run that file type: ./updater.ps1)
5. The updater will check for an update and then ask if you want to update. If so, it will take care of everything for you.
6. Once the updater is done, restart the codeOrganizer service

A log file will be written to the Logs folder located in the same update folder as the updater.