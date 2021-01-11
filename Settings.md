## Settings

You install this plug-in from the AltUI App store. After installation you will see an error message letting you know the plug-in needs to be setup with the Ezlo controller parameters. Go to the Settings Tab of the plug-in.

![Plugin Settings](https://raw.githubusercontent.com/reneboer/wikiImages/master/EzloBridge_Settings.png)

* Ezlo Hub IP Address : 
  the local IP address of your Ezlo controller. Use a static address for your controllers.

* Ezlo Hub User ID : 
  the user ID used to log on to the Vera App.

* Athenticated Access : 
  Yes, if authentication to access hub is required. 

* Ezlo Hub Password : 
  the password for the user ID. Only if authenticated access is Yes.

* Ezlo Hub Serial : 
  the serial number of the controller. You find this in the menu bar of the Vera App. Only if authenticated access is Yes.

* House Mode Mirroring : 
  1. No Mirroring ; the House Mode is independent
  2. Local Mirrors Remote ; if the Ezlo House Mode changes, openLuup will follow
  3. Remote Mirrors Local ; if the openLuup House Mode changes, the Ezlo will follow.

* Bridge Scenes : 
  1. No ; Ezlo scenes will not be available on openLuup
  2. Yes ; The Ezlo scenes will be available to run from openLuup.

* Clone Rooms : 
  1. No ; A room Ezlo-[Serial] will be created and all bridged devices and scenes will be placed in it.
  2. Yes ; The Ezlo room names will be created on openLuup and the devices will be placed in those rooms.

* Full status interval : 
  it is possible that a message from the Ezlo Hub is missed or a command does not get executed. To mitigate this effect a periodic full refresh of the devices and scenes is done at this interval.

* Reload when device added/removed : (not yet implemented)
  1. No; do not reload luup when a device is added/removed from the Ezlo controller.
  2. Yes; reload luup when a device is added/removed from the Ezlo controller. This will make new devices appear automatically on openLuup, but may trigger more reloads if you make a lot of changes.

* Log level : To set the details written to the openLuup log file.

Click the Save Changes button to save the settings. This will trigger a luup reload.