1. Nokia N900 (Maemo 5/Freemantle with Power Kernel)
    * Initial port complete 
    * Qt-compatible transport working!
1. Nokia N9 (Meego/Harmattan)
    * Initial port complete 
    * Qt-compatible transport working!
1. Android
1. iPhone (iOS)
1. Symbian

NORM is now compatible with the [Qt framework](http://qt.digia.com/).  The transport is encapsulated in a [QIODevice](http://doc.qt.digia.com/qt/qiodevice.html) class, [QNormTransport](https://github.com/MobileEmergencyCommunicationsProject/manetsuite/tree/master/qnormtransport).  [QNormTransportTest](https://github.com/MobileEmergencyCommunicationsProject/manetsuite/tree/master/qnormtransporttest) tests NORM's streaming ability.  [QNormFileTransportTest](https://github.com/MobileEmergencyCommunicationsProject/manetsuite/tree/master/qnormfiletransporttest) tests NORM's file transport ability.  There is no test for NORM's object transport ability.

As further proof that NORM is both working and Qt-compatible, there is [mping](https://github.com/MobileEmergencyCommunicationsProject/manetsuite/tree/master/mping).  mping sends short messages to a multicast group.  The sender displays the messages it sends.  Receivers display the messages they receive.  mping has a simple graphical user interface that is compatible with the N900 and N9 phones as well as the Linux desktop.