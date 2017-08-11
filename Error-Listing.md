The Error Listing window is used to display error from a program compile (RPG, C/C++, COBOL, CL). To do this, double click on the "Double click to change object" item, which will load a popup.

In this window, specify the name of the program/module you tried to create and what library you tried to create it in; then press Select.

Double clicking on an error will take you to the line and column (if available) of the error if the related file is open in a tab.

![](http://i.imgur.com/BJI5zdn.png)

For the error listing the work, your create commands require `OPTION(*EVENTF)` on them:

```
CRTBNDRPG PGM(%openlib%/%openmbr%) SRCFILE(%openlib%/%openspf%) OPTION(*EVENTF)
CRTBNDCL PGM(%openlib%/%openmbr%) SRCFILE(%openlib%/%openspf%) OPTION(*EVENTF)
CRTSQLRPGI OBJ(#LALLAN/TESTPGM) SRCFILE(#LALLAN/QRPGLESRC) SRCMBR(*OBJ) COMMIT(*NONE) OPTION(*XREF *EVENTF)
CRTBNDC PGM(%openlib%/%openmbr%) SRCFILE(%openlib%/%openspf%) DBGVIEW(*SOURCE)
CRTBNDRPG PGM(#LALLAN/BUILD) SRCSTMF('RelicPackageManager/QSOURCE/BUILD.SQLRPGLE') OPTION(*EVENTF)
```