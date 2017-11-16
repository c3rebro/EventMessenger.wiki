# Create Responses #

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img1E1.jpg)

After creating an event you might want to add one or more responses to it . Please right click on your event in the main window and select "Add / Edit Reponse" to do so.

### Select a Response

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img20.jpg)

<details>

<summary>Click for english description</summary>
<br></br>
1. Please choose a unique name for your new response.

+ Not mandatory: you could add a description to the response wich will be shown in the "add response" overview window when hovering over the response with your mouse arrow.
2. Select your desired type of response:
+ "Device: KNX":
  + interact with bus-driven-devices like relays, light switches and much more from "knx" systems.
+ "Message EMail":
  + Will send an EMail to one or more reciepents
+ "Message: Telegram IM":
  + Will send instant messages to mobile devices (WhatsApp like)
3. Click on "Configure Response" to setup you desired response
4. Clicking "Add Response" will add the response to the queue that will be processed when the event is fired.
     By clicking the "OK" Button your entire queue will be added to your event.

**BE AWARE:** You could only add responses that has been configured beforehand.

</details>

### Adding E-Mails

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img20.jpg)

<details>
<summary>Click for english description</summary>
<br></br>

1. Please provide a sender in the "From" box using the format user@emailserver.domain
2. Continue to add one or more reciepents. You could add more than one by seperating them with a semicolon.
3. Choose a subject.
4. Specify the message that should be send to all reciepents. You could make use of placeholders that will be replaced in the following manner:

+ You could use the following placeholders:
  + '$lockname' = will be replaced by the name of the lock on which the event has been arised
  + '$lockphi' = ... by the serialnumber (phi) of the lock ...
  + '$transpondername' = ... by the name of the transponder owner ...
  + '$transponderphi' = ... and its phi ...
  + '$datetime' = ... by the time, the event has been received from the EventMessenger
  + '$accessresult' ... by the result of the particular event (e.g. access granted)

  **Hint:** If you leave this blank, a default Message will be send in english.

  **BE AWARE:** Availability of placeholders is bound to the event type. A doormonitoring event for example doesnt know anything about the transponder owner. With that said, $transpondername and $transponderphi will be replaced with "$dontcare" if used in an doormonitoring event.
5. Please click on "SMTP Settings" to setup the mailserver you would like to use to send the email messages.

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img2E.jpg)

    **HINT:** Adding emails without a valid smtp server configuration is not allowed.

+ Add the smtp servername with respect of the following format: 'servername.domain'
+ Specify a smtp server port to use.
+ If the Server needs or allows SSL / TLS please check the correspondig box.
+ Check the "Use Credentials" checkbox if authentication is mandatory.

    Apply the smtp server settings to your message by clicking "OK".

<br></br>

    Click on "OK" in your email message dialog to finish the message setup.

</details>

### Adding KMTronic Web Relays

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img25.jpg)

<details>
<summary>Click for english description</summary>
<br></br>

1. Please select a supported type of device.
2. Please provide the IP address or hostname along with the TCP port that should be used to contact the Device.
3. Continue to provide the login credentials.
4. When finished, right click in a blank area within the "Relay Configuration" Group Box on the right.

![](http://www.eventmessenger.hyperstack.de/chm_en/Content/img27.jpg)
5. Open the Configuration Dialog for the "Web Relay" Device by selecting "Add new Relay Contact..."
</details>
