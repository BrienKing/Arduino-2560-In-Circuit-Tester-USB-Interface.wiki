The script library allows you to manage all your Scripts.  You might have scripts to test specific things that are shared between boards such as POKEY tests, or RAM tests.  This will keep you from duplicating work and you can share your scripts with other people.

There is one script in there by default that should not be removed.  It's the template that all other scripts get created from.  That script is called "NewTestTemplate.cs".  **If you modify it to add your own default code/comments this file may be overwritten in future versions.**

This script will require at a minimum (as will all scripts) this:

```C#
public override void StartTest()
{
	if (Tester == null)
	{
		DisplayError("You must connect to the device first.");
		return;
	}

}
```



[[https://github.com/BrienKing/Arduino-2560-In-Circuit-Tester-USB-Interface/blob/master/Documentation/ScreenShots/Scripts%20Library.png]]