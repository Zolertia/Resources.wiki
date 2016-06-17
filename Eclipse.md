# Configure Eclipse to develop and debug with the Zolertia devices

The following is a step-by-step guide on how to set up Eclipse to work with the Zolertia zoul-based devices, such as the [[RE-Mote]] or the [[Firefly]].

The instructions above are meant for Ubuntu-based systems, any specific configuration for Windows or OSX is out of the scope of these page.  Zolertia has released a Virtual Machine image (soon to be published), with Eclipse already configured, using [VMWare](http://www.vmware.com/) it can be ran on the aforementioned mentioned OS.

## Download Eclipse and requirements

At the moment of writing this tutorial the following versions were used:

[Download Eclipse Kepler (C/C++)](https://eclipse.org/downloads/packages/eclipse-ide-cc-developers/keplersr2)

Or use this permanent link to download [Eclipse Kepler SR2 32-bit version for Linux](http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/kepler/SR2/eclipse-cpp-kepler-SR2-linux-gtk.tar.gz)

Then run the following command to unpack:

````
tar -xzf eclipse-cpp-kepler-SR2-linux-gtk.tar.gz
````

Run Eclipse and select your `workspace` location to whatever you prefer.  In the next steps we are going to use the `Contiki` location instead as we will import it as an existing project.

[![](http://i.imgur.com/2do49a4.png)](http://i.imgur.com/2do49a4.png)

## Install ARM plugin

Next 

http://gnuarmeclipse.github.io/plugins/install/