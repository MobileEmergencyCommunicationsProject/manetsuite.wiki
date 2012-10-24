Many people use [Dropbox](https://www.dropbox.com) to share documents and keep directories in sync across any number of devices.  The purpose of Multicast Dropbox is to share and sync in a mobile ad hoc network using reliable multicast.

Implement Multicast Dropbox for:

1. Nokia N900 (Maemo 5/Freemantle with Power Kernel)
1. Nokia N9 (Meego/Harmattan)
1. Android
1. iPhone (iOS) 
1. Symbian


The initial version for N9, N900, and Linux desktop is working!  It has issues but succeeds in proving the concept.  The issues are:

1. The UI needs improvement. 
    * Choosing files is both ugly and tedious.
    * Using platform-specific [QML](http://qt-project.org/doc/qt-4.8/qtquick.html) will help.
    * Choosing more than one file at a time is the biggest problem  The generic QML list box does not support multiple selection.
1. This version transmits each file only once.
    * Dropbox clients usually sync automatically.  This requires further study.