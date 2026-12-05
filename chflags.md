# chflags

hide a folder from Finder (stays accessible in Terminal)

    chflags hidden ~/Desktop/myfolder


unhide a folder (make it visible again in Finder)

    chflags nohidden ~/Desktop/myfolder


hide a file

    chflags hidden ~/Desktop/secret.txt


apply recursively to all files in a directory

    chflags -R hidden ~/Desktop/myfolder


check current flags on a file or folder

    ls -lO ~/Desktop/myfolder



# Flags

    hidden      hide from Finder / file pickers (UF_HIDDEN)
    nohidden    remove hidden flag
    uchg        make file immutable (user cannot change or delete)
    nouchg      remove immutable flag
    -R          recursive


# Windows equivalent (attrib)

hide a folder from File Explorer

    attrib +h C:\Users\username\Desktop\myfolder


unhide it

    attrib -h C:\Users\username\Desktop\myfolder


hide recursively (folder + all contents)

    attrib +h /s /d C:\Users\username\Desktop\myfolder



# Notes

- chflags is macOS only — not available on Linux
- hidden flag hides from Finder and open/save dialogs, but not Terminal
- To show hidden items temporarily in Finder: Cmd+Shift+.
- To show hidden items in File Explorer: View → Show → Hidden items

