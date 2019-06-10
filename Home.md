# Behaivor
<br>
if you need help execute<br>
`backup -h`<br>
<br>
First of you have to understand this script is meant to be used without root with some exceptions, otherwise it'll cause errors.<br>
<br>
By default this program will creaate this directory -> `$HOME/.backup`.<br>
In this directory it'll save all the users configuration like:<br>
Default text editor.<br>
backup list location.<br>
(config file location is not cuztomizeable unless you modify the source code)<br>
and backup folder location.<br>
<br>
By default the backup folder location will be `$HOME/.backup/backup`,<br>
inside this folder there will be created each backup folder.<br>
Inside this folder there will be a file with each date that a backup was made, and a file by date with the time.
The program will create a folder for each date and inside this one there will be all the backups on the corresponding date.<br>
But I DO NOT RECOMMEND YOU TOUCH THESE FILES.<br>
although the data is simple enough that if you have at least two neurons you wont brake anything this script is pretty dumb.<br>
