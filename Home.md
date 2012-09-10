Welcome to the manetsuite wiki!

NEWS: **We lost our colocation site on September 9, 2012.**  We will be moving the wikis and the git repositories to GitHub over the next few days.

The MANET Suite is a collection of free, open source applications for creating and using Mobile Ad Hoc Networks on smart phones. Phones work together over WIFI to build a network off the public infastructure. These applications are intended for use in a public emergency, such as an earth quake or a mud slide, by citizen first responders. With them, people can share files, audio, and video over WIFI.

Other projects (citation needed) use modified commodity WIFI routers to create a mesh network backbone over which unmodified WIFI devices can communicate. What happens when there aren't any such routers? The purpose of the MANET Suite is to create MANETs wherever there are smart phones. These could be very useful after an emergency or at big, public gatherings to disseminate information about the situation.

This project begins with source code from  the [U. S. Naval Research Laboratory](http://cs.itd.nrl.navy.mil/products/), including implementations of OLSR and SMF. We can deliver content reliably over MANETs using  [NORM](http://cs.itd.nrl.navy.mil/work/norm/index.php), a NACK-oriented reliable multicast transport protocol. We can generate plenty of test data with  [MGEN](http://cs.itd.nrl.navy.mil/work/mgen/index.php).

Our tasks include:

1. Port NRL SMF to various phones
    * Nokia N900 (Maemo 5/Freemantle with Power Kernel)
        * Initial port complete
        * There is an issue with iptables: NFQUEUE isn't supported. This means that it isn't possible to intercept and resequence locally generated, outbound IP multicast packets. 
    * Android
        * Issue: packet filtering requires rooting Android 
    * iPhone (iOS)
        * Issue: packet filtering requires jailbreaking iOS 
1. Port NRL OLSR to various phones
    * Nokia N900 (Maemo 5/Freemantle with Power Kernel)
        * Initial port complete 
    * Android
    * iPhone (iOS) 
1. Port NRL NHDP to various phones
    * Nokia N900 (Maemo 5/Freemantle with Power Kernel)
    * Android
    * iPhone (iOS) 
1. Port NORM to various phones
    * Nokia N900 (Maemo 5/Freemantle with Power Kernel)
        * Initial port complete 
    * Android
    * iPhone (iOS) 
1. Port MGEN to various phones
    * Nokia N900 (Maemo 5/Freemantle with Power Kernel)
        * Initial port complete 
    * Android
    * iPhone (iOS) 
1. Determine how to assign unique IP addresses in the MANET
1. Create compelling applications that use the MANET
    * Video streaming and playing over MANET
    * Audio streaming and playing over MANET
    * Multicast [Dropbox](https://www.dropbox.com/) clone