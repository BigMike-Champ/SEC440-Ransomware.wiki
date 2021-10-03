# Mitigation

## Backup Solution
The environment this was setup on was a network containing two Windows 10 pcs. One would act as the user/target of a ransomware attack and one would be the backup server/machine. The service used was a Opensource service called [Urbackup](https://www.urbackup.org/). This service requires a Server and a client to be installed.

### Server:
To install the backup server you have to first create a partition on windows for backups to go to. To do this we utilized the built in disk manager and first added a hard disk through VMware and then went and then in the Windows VM made a partition on that disk called E:/ for backups.


Below is an image showing the current backups
![](https://github.com/BigMike-Champ/SEC440-Ransomware/blob/main/Backup%20Images/Server%20Backup%20Log.PNG)

Then we downloaded the server.exe file from the [Urbackup](https://www.urbackup.org/) website, ran it and then went to localhost:55414. 
![](https://github.com/BigMike-Champ/SEC440-Ransomware/blob/main/Backup%20Images/Server%20HomeScreen.PNG)
After this a rule has to be made to allow port 55414 through the firewall. In the settings tab the location for the Backup storage has to be given, for us it was in E:/Backups. Then in the Client tab different file exceptions or system exceptions can be defined, however for demonstration purposes we left it as is. 
![](https://github.com/BigMike-Champ/SEC440-Ransomware/blob/main/Backup%20Images/Server%20Location%20Setting.PNG)
### Client:

For the client we had to install it on a different machine utilizing the client download from the [Urbackup](https://www.urbackup.org/) website. Overall the setup really only involved selecting what would be backed up and how often it would be backed up to the server. The connection is automatic as it searches to find Online Backup server that are available and then follows through the backup on port 54414. Also different specific file and Image backup intervals and depths can be set. 
![](https://github.com/BigMike-Champ/SEC440-Ransomware/blob/main/Backup%20Images/Client%20Settings.PNG)