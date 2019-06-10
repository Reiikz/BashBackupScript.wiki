Welcome to the BashBackupScript wiki!

# Behaivor

if you need help execute
`backup -h`

First of you have to understand this script is meant to be used without root with some exceptions, otherwise it'll cause errors.

By default this program will creaate this directory -> `$HOME/.backup`.
In this directory it'll save all the users configuration like:
Default text editor.
backup list location.
(config file location is not cuztomizeable unless you modify the source code)
and backup folder location.

By default the backup folder location will be `$HOME/.backup/backup`,
inside this folder there will be created each backup folder.
Inside this folder there will be a file with each date that a backup was made, and a file by date with the time.
The program will create a folder for each date and inside this one there will be all the backups on the corresponding date.
But I DO NOT RECOMMEND YOU TOUCH THESE FILES.
although the data is simple enough that if you have at least two neurons you wont brake anything this script is pretty dumb.
