Welcome to the manetsuite wiki!

The MANET Suite is a collection of free, open source applications for creating and using Mobile Ad Hoc Networks on smart phones. Phones work together over WIFI to build a network off the public infastructure. These applications are intended for use in a public emergency, such as an earth quake or a mud slide, by citizen first responders. With them, people can share files, audio, and video over WIFI.

Other projects (citation needed) use modified commodity WIFI routers to create a mesh network backbone over which unmodified WIFI devices can communicate. What happens when there aren't any such routers? The purpose of the MANET Suite is to create MANETs wherever there are smart phones. These could be very useful after an emergency or at big, public gatherings to disseminate information about the situation.

This project begins with source code from  the [U. S. Naval Research Laboratory](http://cs.itd.nrl.navy.mil/products/), including implementations of OLSR and SMF. We can deliver content reliably over MANETs using  [NORM](http://cs.itd.nrl.navy.mil/work/norm/index.php), a NACK-oriented reliable multicast transport protocol. We can generate plenty of test data with  [MGEN](http://cs.itd.nrl.navy.mil/work/mgen/index.php).

Our tasks include:

1. Port [NRL SMF](./wiki/NRL-SMF-Status) to various phones
1. Port [NRL OLSR](./wiki/NRL-OLSR-Status) to various phones
1. Port [NRL NHDP](./wiki/NRL-NHDP-Status) to various phones
1. Port [NORM](./wiki/NORM-Status) to various phones
1. Port [MGEN](./wiki/MGEN-Status) to various phones
1. Determine how to assign [unique IP addresses](./wiki/IP-Address-assignment) in the MANET
1. Create compelling applications that use the MANET
    * Video streaming and playing over MANET
    * Audio streaming and playing over MANET
    * [Multicast Dropbox](./wiki/Multicast-Dropbox-status) clone

In the MANET Suite, the NRL products are implemented in C++.  The original contributions are implemented in a combination of C++ and [QML](http://qt-project.org/doc/qt-4.8/qtquick.html) using the [Qt framework](http://qt.digia.com/).  The Qt framework was chosen because it is massively cross-platform.  It runs on all of the popular mobile phones as well as all popular desktops and embedded systems.

The MANET Suite has a [release plan](./wiki/Release-Plan).

Please [contact us](https://github.com/MobileEmergencyCommunicationsProject) if you want to contribute.