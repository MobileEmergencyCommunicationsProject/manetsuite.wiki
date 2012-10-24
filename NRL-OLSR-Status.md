NRL OLSR Status

1. Nokia N900 (Maemo 5/Freemantle with Power Kernel)
    * Initial port complete 
1. Nokia N9 (Meego/Harmattan)
    * Initial port complete 
    * GUI prototype complete
1. Android
1. iPhone (iOS)
1. Symbian


The [GUI for OLSR on Meego/Harmattan](https://github.com/MobileEmergencyCommunicationsProject/manetsuite/tree/master/olsrguiharmattan) mimics [NRL's OLSR GUI](https://github.com/MobileEmergencyCommunicationsProject/manetsuite/tree/master/olsrgui) for Linux.

There is a test tool, [olsrguitest](https://github.com/MobileEmergencyCommunicationsProject/manetsuite/tree/master/olsrguitest), for debuggin the OLSR GUI.  It implements nrlolsrd's client API.  For each query (e.g. neighbors, routes, settings), it returns random but well formatted responses.  It displays a log of the requests it receives and the responses it sends.

Both the OLSR GUI and olsrguitest build on [QPipe](https://github.com/MobileEmergencyCommunicationsProject/manetsuite/tree/master/qpipe), a [QIODevice](http://doc.qt.digia.com/qt/qiodevice.html) that encapsulates the datagram type (SOCK_DGRAM) of UNIX domain socket (AF_UNIX).


 