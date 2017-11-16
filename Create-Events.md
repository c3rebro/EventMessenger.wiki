# Create Events #

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img3D1.jpg)

In order to respond to events from the locking system management software (LSM Basic Online) you need to create these events in the EventMessenger Software.

    Please do a "right mouse button press" on an empty space within the 
    EventMessenger Software and select the only available option "Add new Event...".

**HINT:** You always need to create an event before adding responses to it.

# Select an Event #

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img44.jpg)


1. Please enter a unique name for the event you would like to create.
    Not mandatory: you could add a description to the event wich will be shown in the main application window when hovering over the event with your mouse arrow.
2. Select from one of three possible types of events:
+ "Unlocking Event":
  + A Transponder has been used on an online lock. The lock has returned an "access denied" or "access granted" event.
+ "Door Monitoring Event":
  + Someone has used a door which is equipped with an properly configured doormonitoring lock resulting in an door monitoring event such as "door has been opened"
+ "Input Event":
  + One of the three physical inputs of an "WaveNetManager RouterNode with IO functions" has changed its state.
4. Click on "Configure Event" to define the criteria on which one or more added responses will be fired up.
5. Click on "OK" to add the configured event.

**BE AWARE:** You could only create events which has been configured beforehand.

# Input Event #

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img12.jpg)

In order to trigger an input event, the EventMessenger software needs the number of the input, the edge type (e.g. rising edge: from logical "0" to logical "1") and the address information from the "locknode" or "routernode with io functionality" device that has fired the input event.

Please follow the steps below to create such setup:

1. Please start by selecting the Input that should be watched at.
2. Define the type of state whose changing will be triggered (also known as "edge detection").
3. Type the address of the regarded device in hexadecimal format.
+ Supportet devices are:
  + WN.LN.C.IO
  + WN.LN.R.IO
  + WNM.LN.C.IO
  + WNM.LN.R.IO
  + WNM.RN.ER.IO
  + WNM.RN.R.IO

You can use the WaveNetManager Software that was shipped with your LSM.Basic.Online Software to determine the address as follows:

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img18.jpg)

     Click on "OK" to finish the Input Event Configuration.

