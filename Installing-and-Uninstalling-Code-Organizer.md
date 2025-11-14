### Installing Code Organizer
To use Code Organizer, there are a couple of prerequisites:

1. You must have PowerShell Version 7.4.x or higher installed
2. You need to install the pode and pode.web modules in PowerShell for ALL USERS. Once you install the pode and pode.web modules, verify that they are available to all users and not just the account that installed the modules. Check by opening the following folder C:\Program Files\PowerShell\7\Modules
If they are not there after you installed them, you can copy them to that folder from the current users Documents\PowerShell\Modules folder. (this folder is either in C:\users\yourUserAccount\Documents OR if your using OneDrive C:\users\yourUserAccount\onedrive\Documents)

Once you have PS 7 installed and the pode/pode.web modules installed:

1. Go to the main page of this repo and open the Installer Folder and download the installer_codeOrganizer.ps1 file
2. Open a PowerShell terminal AS ADMINISTRATOR and change to the directory that you downloaded the file to
3. Run: pwsh.exe -executionpolicy bypass -file installer_codeOrganizer.ps1
4. Walk through the installer (answer YES). This will setup the folders, download the files, create a shortcut to start/stop the service and install the service

NOTES# 
1. If the installer finds a version of Code Organizer, it will automatically go to the uninstaller with no option of install
2. If you have the Windows Firewall on (You should!) it may ask to add an exception for the port number after install and the service starts up
3. There will be a shortcut on your desktop to Start and Stop the service as you see fit. The service is set to automatic and will start with Windows

### Un-Installing Code Organizer

1. To un-install Code Organizer, re-run (or download and re-run) the installer as specified above. The installer will see that you have Code Organizer already installed and will run the un-installer and ask if you would like to remove it. This will stop the service, remove the service, remove the files and remove the desktop short cut (Dont forget to run the PS Terminal AS ADMINISTRATOR)
