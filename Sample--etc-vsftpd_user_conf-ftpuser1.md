```
# Example config file for an authorized user of the ftp service for hydraDAM
#
# commands allowed for this authorized user
cmds_allowed=get,ls,put,cd,mkdir,rm,rmdir,PUT,PWD,CWD,SYST,FEAT,STOR,LIST,MKD,DELE,RMD,GET,EPSV,PASV,RETR,TYPE,NOOP,EXIT,QUIT
```
The lowercase commands are shell commands; the ALLCAPS commands are ftp commands. Your ftp client and/or vsftpd log will show what commands spark which error messages - correlate those against the cmds_allowed list if you have trouble.