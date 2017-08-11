With a bind, you can execute a compile command and then return errors for the compile. When you create a new configuration, there should be some predefined bindings for you. To run a command binding, double click on the binding with your pointer.

## Errors

```
CRTBNDRPG PGM(%openlib%/%openmbr%) SRCFILE(%openlib%/%openspf%) OPTION(*EVENTF) DBGVIEW(*SOURCE)
ERRORS %openlib% %openmbr%
```

A bind can execute any system command you would like. `ERRORS` is a command used by IBMiCmd to return the error listing for a certain object.

## Variables

The values in the `%` (Percent) symbols are variables. These are the available variables:

`%curlib%` - current library
`%user%` - current user
`%host%` - current system

##### Values that work when a source member tab is open
* `%openlib%` - source member's library - when compiling source members
* `%openspf%` - source member's source physical file - when compiling source members
* `%openmbr%` - source member's name - when compiling source members

##### Values that work when a IFS stream file tab is open (NppFTP)
* `%file%` - Open file's name - for IFS files
* `%ext%` - Open file's extension - for IFS files.