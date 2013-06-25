```
# Example config file for an authorized user of the ftp service for hydraDAM
#
# commands allowed for this authorized user
cmds_allowed=get,ls,put,cd,mkdir,rm,rmdir,PUT,PWD,CWD,SYST,FEAT,STOR,LIST,MKD,DELE,RMD,GET,EPSV,PASV,RETR,TYPE,NOOP,EXIT,QUIT
```
The lowercase commands are shell commands; the ALLCAPS commands are ftp commands. This sample config file allows this user to create directories/upload directory trees (mkdir, MKD) and to remove them (rm, rmdir, DELE, RMD). You may wish to restrict certain users' ability to remove files and directories. 