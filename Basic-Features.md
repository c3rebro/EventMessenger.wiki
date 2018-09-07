# Main Menu #

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img16.jpg)

### File ###
+ "Open Project":
  + Open a previously saved project.
+ "Save":
  + If you select the "Save" option, the Events and Responses you have created could be saved to a default database. These could be automatically loaded after program start.
+ "Save as...":
  + You might want to create more than one Project. Just save it to a different location than the default "database.xml"

### Options ###

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img39.jpg)

+ "Language":
  + Please select your preferred default language.
+ "Load default Database automatically":
  +  After saving you current setup as default project. You could enable this feature to load this defaut project database every time the software is started.

### Help ###

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img35.jpg)

+ "Check for Updates":
  + If checked, the software will contact the main project site to check for any newer version of the software. If any, the user will be asked if the update should be applied.
+ "Help":
  + Show this Help Message
+ "Console":
  + The Console enables the user to verify the configuration of the events and added responses without having a complete online lockings system available.

### Debug Console ###

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img1B1.jpg)

The Debug Console could be used to generate virtual locking system events without having a real setup. Thus, giving the ability to the user to validate the project setup within the EventMessenger application.

The EventMessenger is capable of handling three different types of locking system events:

+ "Unlocking Events"
  + A transponder has been used on a lock with a "WaveNet" connection to the LSM.Basic.Online Software. This could be either result in an "access granted" or "access denied" by the lock. The virtual transponder and lock will always have a fixed name and serial number.
+ "Input Events"
  + A "WaveNetManager RouterNode with IO functions" has three physical inputs. The EventMessenger software could be used to determine if there were changes on the potentials of these inputs.
+ "Door Monitoring Events"
  + A special kind of SimonsVoss Lock called "DoorMonitoring Lock" has abilities to determine if there were chages on the doorstatus itself. That means the Lock could inform wether the door is in an opened, closed or locked state.

**BE AWARE:** The EventMessenger won't be able to retrieve events from the Locking Management System Software as long as the Console Window will be opened at application start. Please disable the console and restart the application to retrieve messages from the locking system software.


