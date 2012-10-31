This page describes the planned releases of MANET Suite. Please [contact us](https://github.com/MobileEmergencyCommunicationsProject) if you want to contribute.

* Release 2.0: Improvements 
    * Capabilities
        * Service discovery
        * Audio streaming
        * Video streaming

    * Features
        * Improved mcshare
            * Transmission rate control
            * Reception progress indicator
            * Native look and feel
            * Better file choosing dialog
            * Option to send files at intervals of time
            * Advertise available files
            * Send files on demand
        * Improved nrlsmf
            * Automatic startup script
            * Control panel
        * Improved nrlolsrd
            * Automatic startup script
            * Control panel
        * Service discovery application
        * Audio streaming application
            * Stream audio files
            * Stream live audio from built-in microphone
        * Video streaming application
            * Stream video files
            * Stream live video from built-in camera(s)

* Release 1.0: First useful release (Date: October 31 2012, git tag: Release-1.0)
    * Capabilities
        * Phones and Linux devices can create a MANET using nrlolsrd and nrlsf
        * mping demonstrates reliable stream transport over IP multicast
        * mcshare demonstrates reliable file sharing over IP multicast 

    * Features
        * NRL MANET applications (nrlolsrd, nrlsmf) working on Nokia N9 & N900 phones
        * NRL protolib ported to Nokia N9 & N900 phones
        * NRL NORM ported to Nokia N9 & N900 phones
        * NRL MGEN ported to Nokia N9 & N900 phones
        * GUI for interacting with nrlolsrd on Nokia N9
        * olsrguitest, an N9 test application for the N9 olsrd GUI
        * mping, a visual test application for the NORM protocol, runs on Linux desktop, N9, and N900.
        * mcshare, a Dropbox replacement for MANETs. 
            * This version is a working prototype
        * QPipe, a Qt QIODevice that encapsulates the datagram (SOCK_DGRAM) type of UNIX domain socket (AF_UNIX)

* Release 0.0: early development (Date: September 12, 2012, not tagged in git)
    * QtCreator project files for building NRL MANET applications for Nokia Linux phones
    * Limited documentation
    * Original code and all project files checked into GitHub