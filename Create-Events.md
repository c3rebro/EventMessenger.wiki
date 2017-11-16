# Create Events #

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img3D1.jpg)

In order to respond to events from the locking system management software (LSM Basic Online) you need to create these events in the EventMessenger Software.

    Please do a "right mouse button press" on an empty space within the 
    EventMessenger Software and select the only available option "Add new Event...".

**HINT:** You always need to create an event before adding responses to it.

### Select an Event 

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

### Input Event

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

### Door Monitoring Events

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img17.jpg)

In order to trigger an doormonitoring event, the EventMessenger software needs the name and serial number informations of the lock that has fired the doormonitoring event along with the desired type of doormonitoring event (e.g. "door has been opend"; "closed"; "locked" "secured" and others). 

Please follow these steps to create such setup:

1. Please begin by adding one or more locks.
2. Check the "consider lockname and/or serialnumber (phi)" checkbox if you would like to apply a filter to this event. Otherwise, every lockname or phi will be recognised regardless its name or phi.
3. Define the name and/or phi of the lock of which you would like to be informed about an unlocking event.

        **HINT:**
        - your input is treated as case insensitive and as a part of a whole search phrase

        Example:
        If you have entered "entrance" as the name of the lock all of the following locknames will return a positive match:
        "main entrance"; "Entrance North"
4. Please select a desired "doormonitoring type". You could add more that one type by repeating steps 3 and 4.
5. Click on "Add" to add the lock with its name and phi (if defined any) and your desired monitoring type.
<br/>

     Click on "OK" to finish your setup.

# Unlocking Event #

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/imgE.jpg)

In order to trigger an unlocking event, the EventMessenger software needs the name and serial number informations from the set of transponder and added lock(s) pairs that has fired the unlocking event along with the desired type of result (access granted, access denied or both). 

The check will always be performed per each transponder. With that said, one will always add one transponder with its name and/or serial number (phi) and one or more locks added to it.

Please follow these steps to create such setup:

1. Please start by adding one lock.
+ Check the "consider lock name and/or phi" option if you do not want to be informed about every lock in the locking system but one or more specific one(s).
+ Define a name and phi for each lock you would like to add.

        **HINT:**
        - your input is treated as case insensitive and as a part of a whole search phrase

        Example:
        If you have entered "entrance" as the name of the lock all of the following locknames will return a positive match:
        "main entrance"; "Entrance North"
2. Click on "Add" to add the lock with its name and phi (if defined any).
3. Continue to add locks as needed.
4. Define the name of the transponder owner and the phi of his/her transponder. See hint under 1.2 about how the check is performed.

        **Hint:** Keep in mind, that you could add more than one transponder at once by seperating the search 
        phrases with a semicolon.

        Example:
        If you would like to check for Mrs. little and Mr. GIANT you could enter "little; giant" as search phrase
        which will return the desired result. Please be aware to specify the phi among the transpondername in order to   
        prevent false-positive results when more than one "little" - phrase exists in the locking system.
        Selecting the "Access Type" could be used to only trigger if the transponder button press resulted in an 
        "access granted" or "access denied". Surely you could select "Trigger Both" if wanted.
        "Apply and Exit" will add the set of transponder and attached locks and finish the unlocking event 
        configuration for one transponder.
