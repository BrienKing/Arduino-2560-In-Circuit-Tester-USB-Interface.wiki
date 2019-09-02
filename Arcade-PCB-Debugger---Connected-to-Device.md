When you are connected to the device, you can send raw commands directly to the device.  What ever you type in will be sent directly to the device with no modifications.  The raw results will then be returned to you.

Every command there is a minimum of a 10ms delay allowing time for the device to respond.  This was done to improve the reliability of the communication with the device and should be taken into consideration when developing scripts.  The software sends the command, waits for 10ms to pass then checks for the response.

* All responses will be returned in ASCII format.
* All responses will return terminated with a ~.
* All values returned will be in HEX format of 0xVV where VV is the hex value.  Some commands return HEX values without the 0x prefix to save on the amount of data returned.  For Example the Read Memory command returns the values as 2 byte HEX values such as 00FFA0... etc...
* Large Responses may have CRLF embedded at certain points as this is necessary on the Arduino side to make sure all the data is sent correctly.  You should remove or ignore all CRLF from the response unless it's part of the actual response.

All responses are the format of:

`[Success|Warning|Error]:[result]`

**Example:**

Send command "V" for Version

**Returns**

Success:In-Circuit Tester USB Interface V1.0 A1~

Send command "Fix My Board"

**Returns**

Error:Unknown Command: Fix My Board~

[[https://github.com/BrienKing/Arduino-2560-In-Circuit-Tester-USB-Interface/blob/master/Documentation/ScreenShots/Connected%20To%20Device.png]]

Every command sent is kept in the history for the life of the application.  As soon as you close the application that history will go away.  You can go through the history and you can resend previous commands.

New for Version 1.1.0.2 is the ability to create Command Scripts which is just basically a list of commands that you can send to the device.

[[https://github.com/BrienKing/Arduino-2560-In-Circuit-Tester-USB-Interface/blob/master/Documentation/ScreenShots/Connected%20To%20Device%202.png]]

All the commands work the same as the single command except it allows you to batch up commands.
* Any line that starts with the pound sign (#) are ignored as a comment.
* All blank lines are ignored
* You can pause the sending of commands with the line @Pause

You can load and save command scripts.

Example Command Script:

```c#
# Pound sign at the front is a comment and this won't be sent to the device.

# Empty lines will also be ignored.
cpu:6502

# You can have it pause by using the @Pause command, it will show the "Continue" and "Stop" buttons.
@Pause

rm:0,1024
```

[[https://github.com/BrienKing/Arduino-2560-In-Circuit-Tester-USB-Interface/blob/master/Documentation/ScreenShots/Connected%20To%20Device%203.png]]

