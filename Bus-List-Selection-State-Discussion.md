The current state of the Bus List looks like ![this](https://photos.google.com/share/AF1QipNDoHJP-XycXyWuct8aNy13pdgsjtLPv2sHBwEGMm_RlVryTNI2Q6RY4b_tp97QbA?key=MXNiczl0NnFUaE5jSkwzNjh5dG5mYTg5T2tDZlRR).

However there are some limitations here:
* This resides in a Fragment that attaches to the DrawerLayout Programmatically as a [Navigation Drawer](https://material.google.com/patterns/navigation-drawer.html?authuser=2)
* [Navigation Drawer](https://material.google.com/patterns/navigation-drawer.html?authuser=2) is used to navigate between different pages in the app. Our app uses this as a selection to change the state of the map, which is not the point of the navigation drawer.
* Furthermore, the Navigation Drawer must be a top level layer, which the bus list selection is not.
* Hence, our use of the [Navigation Drawer](https://material.google.com/patterns/navigation-drawer.html?authuser=2) is not to material spec.

Currently, [Pull Request #285](https://github.com/rectangle-dbmi/Realtime-Port-Authority/pull/285) needs to be pushed but is blocked because of this. This is because the Snackbar is a layer underneath the Navigation Drawer when it should be at a level above it.

We need a new way to represent the Bus List. 

Today, we will discuss three things:
1. Long-term state of the Bus List Selection
* Short-Term fix [Pull Request #285](https://github.com/rectangle-dbmi/Realtime-Port-Authority/pull/285)
* How can we transition from the short term solution to a long term solution

We are to convene in our Slack Channel.

Attendees:
* @Epicstar
* @mikeantonacci
* @TheAndroidMaster
* Pgh_bus_info