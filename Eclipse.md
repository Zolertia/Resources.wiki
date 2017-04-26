# Configure Eclipse to develop and debug Contiki applications with Zolertia devices

![](http://i.imgur.com/IP3XBTQl.jpg)

The following is a step-by-step guide on how to set up Eclipse to work with the Zolertia zoul-based devices, such as the [[RE-Mote]] or the [[Firefly]].

The instructions above are meant for Ubuntu-based systems, any specific configuration for Windows or OSX is out of the scope of these page.  Zolertia has released a Virtual Machine image (soon to be published), with Eclipse already configured, using [VMWare](http://www.vmware.com/) it can be ran on the aforementioned mentioned OS.

This guide also assumes you have the toolchain and support for the Zolertia `RE-Mote` and `zoul-based` boards, if not please go through the following guides:

* [[Get the source code | https://github.com/Zolertia/Resources/wiki/Get-the-Code]]
* [[Install the Zolertia platform toolchain | Toolchain-and-tools]]
* [[Programming the Zolertia platforms | Program-the-Zolertia-platforms]]

## Required steps

* [Download Eclipse and requirements](#eclipse_download)
* [Install ARM plugin](#eclipse_ARM_plugin)
* [Importing Contiki to Eclipse](#eclipse_import_contiki)
* [Configuring the toolchain in Eclipse](#eclipse_configuration)
* [Compiling a Contiki application using Eclipse](#eclipse_compiling)
* [Flashing a Zolertia RE-Mote over USB using Eclipse](#eclipse_usb_flash)
* [Opening a serial console debug output in Eclipse](#eclipse_console)
* [Flashing a Zolertia RE-Mote over JTAG using J-Link](#eclipse_jlink_flash)
* [Configuring Contiki for JTAG debugging](#eclipse_contiki_dbg)

<a name="eclipse_download"/>
## Download Eclipse and requirements

![](http://i.imgur.com/wEih8EM.png)

At the moment of writing this tutorial the following versions were used:

[Download Eclipse Kepler (C/C++)](https://eclipse.org/downloads/packages/eclipse-ide-cc-developers/keplersr2)

Or use this permanent link to download [Eclipse Kepler SR2 32-bit version for Linux](http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/kepler/SR2/eclipse-cpp-kepler-SR2-linux-gtk.tar.gz)

Then run the following command to unpack:

````
tar -xzf eclipse-cpp-kepler-SR2-linux-gtk.tar.gz
````

Run Eclipse and select your `workspace` location to whatever you prefer.  In the next steps we are going to use the `Contiki` location instead as we will import it as an existing project.

[![](http://i.imgur.com/2do49a4.png)](http://i.imgur.com/2do49a4.png)

<a name="eclipse_ARM_plugin"/>
## Install ARM plugin

Next we need to install the [GNU ARM Eclipse plugin](http://gnuarmeclipse.github.io/plugins/install).  There are several ways to install (check [here](http://gnuarmeclipse.github.io/plugins/install)), we will use Eclipse Marketplace.

Open the `Help` menu then `Eclipse Marketplace`:

[![](http://i.imgur.com/iV1p1MY.png)](http://i.imgur.com/iV1p1MY.png)

Then `find` the GNU ARM Eclipse plugin in the `Find` textbox.  The current version used at the moment of writing this guide is the `2.12.1`:

[![](http://i.imgur.com/boaGAA1.png)](http://i.imgur.com/boaGAA1.png)

Check the options shown on the image, then accept the required licenses

[![](http://i.imgur.com/PhqN8ed.png)](http://i.imgur.com/PhqN8ed.png)

[![](http://i.imgur.com/N4RRcaQ.png)](http://i.imgur.com/N4RRcaQ.png)

And you are done! It should start installing right away.  As a caveat, I had to repeat this process at least two times, perhaps with issues with the Eclipse repository, as it was not resuming the process after an early exit because it was not able to retrieve the packages.

[![](http://i.imgur.com/bLA9NEl.png)](http://i.imgur.com/bLA9NEl.png)

Restart afterwards:

[![](http://i.imgur.com/nZPzbYM.png)](http://i.imgur.com/nZPzbYM.png)

Install also the `C/C++ GDB hardware Debugging support`.  Open the `Help` menu and click on the `Install New Software...` option:

[![](http://i.imgur.com/3zmoNLB.png)](http://i.imgur.com/3zmoNLB.png)

<a name="eclipse_import_contiki"/>
## Importing Contiki to Eclipse

Next we are going to import the existing Contiki directory into Eclipse as an `Existing Code as Makefile Project`.  Open the `File` menu and select `Import...`:

[![](http://i.imgur.com/PMKEtuq.png)](http://i.imgur.com/PMKEtuq.png)

Name your project as you want (I used `contiki`), and select the `Cross ARM GCC` toolchain.

[![](http://i.imgur.com/ZMRRC18.png)](http://i.imgur.com/ZMRRC18.png)

The newly imported `contiki` project should look like above:

[![](http://i.imgur.com/Ad38qsi.png)](http://i.imgur.com/Ad38qsi.png)

<a name="eclipse_configuration"/>
## Configuring the toolchain in Eclipse

Next we will configure the project and the toolchain options.  Open the `Project` menu and click on `Properties`:

[![](http://i.imgur.com/njBrFf6.png)](http://i.imgur.com/njBrFf6.png)

Click and expand the `C/C++ Build` tab and go to the `Settings` option.  In the `Toolchains` tab configure as shown below:

[![](http://i.imgur.com/pVsaUuh.png)](http://i.imgur.com/pVsaUuh.png)

Next expand the `C/C++ General` menu and click on `Paths and Symbols`-  In the `Includes` tab we are going to add the libraries and locations to include in our project.  Click `Add...` and then `File system` to search for the Contiki directories to add:

[![](http://i.imgur.com/npFCezg.png)](http://i.imgur.com/npFCezg.png)

Add also the compiler specifics libraries:

[![](http://i.imgur.com/OSQFxFo.png)](http://i.imgur.com/OSQFxFo.png)

[![](http://i.imgur.com/v8ZacLg.png)](http://i.imgur.com/v8ZacLg.png)

Below is a list of the Contiki libraries added:

[![](http://i.imgur.com/QahKsJ1.png)](http://i.imgur.com/QahKsJ1.png)

[![](http://i.imgur.com/OGPHRj6.png)](http://i.imgur.com/OGPHRj6.png)

Next open the `Source Location` tab and include the following folders:

[![](http://i.imgur.com/4qA2qkf.png)](http://i.imgur.com/4qA2qkf.png)

Now open the `C/C++ Build` menu and click on `Build Variables`.  We are going to define Contiki-specifics variable to be used when compiling project and examples in Eclipse:

| Variable | Type  | Value  | Description  |
|---|---|---|---|
| `BOARD`              | String  | BOARD=remote-revb    | Zoul-based platform  |
| `TARGET`             | String  | BOARD=zoul      | Zolertia Zoul module                  |
| `CONTIKI_BUILD_LOC`  | String  | path_to_example | The location of the application |
| `CONTIKI_APP`        | String  | app_name.ext    | Application name and binary extension (.bin/.elf)

The image below shows the above configuration for the `zoul-demo` example in the `examples/zolertia/zoul` folder:

[![](http://i.imgur.com/aCGMC8I.png)](http://i.imgur.com/aCGMC8I.png)

Next in the `C/C++ Build menu` open the `Builder Settings` tab and fill as shown:

[![](http://i.imgur.com/tpGpue7.png)](http://i.imgur.com/tpGpue7.png)

And in the `Behaviour` tab configure as shown:

[![](http://i.imgur.com/0wzmrxh.png)](http://i.imgur.com/0wzmrxh.png)

The following is not mandatory to configure, but I wanted to have editor options enabled such as highlight the current line, see the line number, etc.  Open the `Windows` menu and then `Preferences`.  Expand the `General` menu and click on `Text Editors`:

[![](http://i.imgur.com/uhIYrNp.png)](http://i.imgur.com/uhIYrNp.png)

<a name="eclipse_compiling"/>
## Compiling a Contiki application using Eclipse

Right-click on the project and select the `Build Project`:

[![](http://i.imgur.com/u0ZbLcZ.png)](http://i.imgur.com/u0ZbLcZ.png)

The application will began to compile:

[![](http://i.imgur.com/7OgGr1y.png)](http://i.imgur.com/7OgGr1y.png)

<a name="eclipse_usb_flash"/>
## Flashing a Zolertia RE-Mote over USB using Eclipse

Now let's configure Eclipse to program the `RE-Mote` over USB.  Right click on the project and select the `Run As` option, then `Run Configurations...`.  Also you could open the `Run` menu and select the `Run Configurations...` option:

[![](http://i.imgur.com/IFkH9n4.png)](http://i.imgur.com/IFkH9n4.png)

On the `C/C++ Application` menu create a new instance (you can just double-click to create).  Select the `Main` tab and configure as shown below:

[![](http://i.imgur.com/7CCG76z.png)](http://i.imgur.com/7CCG76z.png)

Next on the `Arguments` tab on the `Program arguments` text box fill as shown below.  Notice you will have to specify the binary name to be flashed to the `RE-Mote` (the same corresponding to `CONTIKI_APP` variable name defined for the builder).  I still have not figured a way to share variables across the build/run blocks.

[![](http://i.imgur.com/t4z5Qy2.png)](http://i.imgur.com/t4z5Qy2.png)

Next to compile and flash an application over USB just click on `Run Configurations` and select our newly created configuration, or hit the `Run Contiki USB Flash` button in the newly expanded toolbar:

[![](http://i.imgur.com/yAGsFkR.png)](http://i.imgur.com/yAGsFkR.png)

<a name="eclipse_console"/>
## Opening a serial console debug output in Eclipse

In Contiki we normally use the `make login` command to open a console debug connection between the Zolertia devices and our host, allowing to visualise the debug output and any information being printed over the USB.  As we did to configure the USB programming now add debug console support:

Open the project `Properties` and on the `Run/Debug Settings` create a new configuration (in our case we named it `Contiki Login`):

[![](http://i.imgur.com/OCx7u7P.png)](http://i.imgur.com/OCx7u7P.png)

Edit and complement in the `Main` tab as follows:

[![](http://i.imgur.com/0QSp3la.png)](http://i.imgur.com/0QSp3la.png)

In the next `Arguments` tab complement as follows:

[![](http://i.imgur.com/J0zqwI8.png)](http://i.imgur.com/J0zqwI8.png)

Running this will create a console connection as shown below:

[![](http://i.imgur.com/OwjtyCS.png)](http://i.imgur.com/OwjtyCS.png)

<a name="eclipse_jlink_flash"/>
## Flashing a Zolertia RE-Mote over JTAG using J-Link

Create a new configuration for the `GDB SEGGER J-Link Debugging`:

[![](http://i.imgur.com/tqYiaRD.png)](http://i.imgur.com/tqYiaRD.png)

In the `Debugger` tab configure the `GDB server` and `GDB client`.  Note we are using as extension `elf` rather than `bin`, as this is the supported binary format of `J-Link`.

[![](http://i.imgur.com/Inf3FCg.png)](http://i.imgur.com/Inf3FCg.png)

[![](http://i.imgur.com/QURMyj2.png)](http://i.imgur.com/QURMyj2.png)

In the `Startup` tab configure as shown below.  These are the commands the `GDB client` will send to the `GDB server`

[![](http://i.imgur.com/lfUsB27.png)](http://i.imgur.com/lfUsB27.png)

[![](http://i.imgur.com/ZFqlJAx.png)](http://i.imgur.com/ZFqlJAx.png)


<a name="eclipse_contiki_dbg"/>
## Configuring Contiki for JTAG debugging

Now we have everything set in Eclipse, and we are now capable of compiling and flashing any Contiki application, even run the debug console in Eclipse.  To debug our application step by step using the Eclipse debug capabilities over JTAG we need to compile Contiki having into consideration the following:

* Turn off any optimization (`CFLAGS += -O0`)
* Generate debugging information (`CFLAGS += -g`)
* Debugging information in DWARF version 2 format (`CFLAGS += -gdwarf-2`)
* Disable the watchdog (in `platforms/zoul/contiki-main.c` comment out [watchdog_init()](https://github.com/contiki-os/contiki/blob/master/platform/zoul/contiki-main.c#L159))
* Disable Power savings (Set `LPM_CONF_ENABLE` to zero, see [here](https://github.com/contiki-os/contiki/blob/master/platform/zoul/contiki-conf.h#L397))

Update (20/06/2016) I currently have the following problem:

[![](http://i.imgur.com/wuuVqQ3.png)](http://i.imgur.com/wuuVqQ3.png)

## Troubleshooting

### Check the JTAG is properly connected

````
-Link is connected.
Firmware: J-Link ARM V8 compiled Nov 28 2014 13:44:46
Hardware: V8.00
S/N: 268006863
OEM: SEGGER-EDU
Feature(s): FlashBP, GDB
Checking target voltage...
Target voltage: 2.56 V
Listening on TCP/IP port 2331
Connecting to target...ERROR: CC2538 (connect):Can not find ICE-Pick (IDCODE mismatch). Expected 0x0B00002F, found: 0x00000000
ERROR: Could not connect to target.
Target connection failed. GDBServer will be closed...Restoring target state and closing J-Link connection...
Shutting down...
````

This means the JTAG connector is connected in the wrong position, the `Target voltage` should be close to `3.3V`.