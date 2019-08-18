This page will have commands that are specific to the Arcade PCB Debugger.

Scripts are written in C# 5.0 and Compiled and Run at the time of the test.  I will be looking at supporting later versions of C#.  But for now it's limited to 5.0, which will still do everything you need, just without some of the nice features of the newer versions of c#.

All scripts should contain the minimum code:

```c#
public override void StartTest()
{
	if (Tester == null)
	{
		DisplayError("You must connect to the device first.");
		return;
	}

}
```

Your script is injected into another script that has a lot of methods already defined to make the scripts easier to create, understand and provides access to the main interface and other pages in the application.

You will have access to 2 main objects in your script:

### Tester
The tester object is the object that allows you to communicate with device used to debug your boards.  If this object is null then you are not connected to the device.

Commands on the tester object:
#### string SendCommand(string p_source, string p_command)
#### string SetCpu(string p_cpuName)
#### byte ReadMemory(int p_address)
#### byte[] ReadMemory(int p_address, int p_length)
#### string WriteMemory(int p_address, int p_value)
#### string WriteMemory(int p_address, int p_length, int p_value)
#### string WriteMemory(int p_address, int p_length, byte[] p_values)
#### string VerifyMemory(int p_address, int p_length, int p_value)
#### string CalculateCrc(int p_address, int p_length)
#### string CalculateSha1(int p_address, int p_length)

### Project
The project object is the project that your script is running from.  If this object is null then you are not running from a project.  Quick Scripts do not run from a project and should not try to access this object.

### Commands (Methods) you have access to:

#### AbortTests()
If you are executing multiple tests at one time, this will cause it to stop processing any more tests.  After calling this method you should call return to exit the test.

```c#
    if (Tester == null)
    {
        DisplayMessage("Connect to Device First");
        AbortTests();
        return;
    }
```

#### AskUser(string p_title, string p_message)
This allows you to ask the user a Yes or No question.  True means they answered Yes and false means they answered No.

```c#
    if (AskUser("Start Test", "Connect Either pin on J13 to Ground near N1.\nConnect Pin 15 (on J14) to Pin 1 of IC N1.\n\n  Pin 1 should be isolated.\n\nClick Yes when you're ready to begin testing.") == false)
    {
        return;
    }
```
#### ConnectToTester(string p_cpu, string p_options)
This will connect to the tester and set it's CPU to the value passed in, optionally passing in any options.  There is no harm in connecting multiple times.
Valid CPUs are currently
* Z80
* 6502
* 6809
```c#
   ConnectToTester("Z80", "");
```
#### DisconnectFromTester()
This will disconnect from the tester.
```c#
   DisconnectFromTester();
```

#### DisplayAlertMessage(string p_message)
This will display the message in small popup window in the lower right corner of your main monitor.  This is useful for displaying information that you don't want to be intrusive, but draws some attention to itself.
```c#
    DisplayAlertMessage("BUS test passed");
```
#### DisplayFile(string p_filename)
This displays a file in another tab.  If you simply pass in the name, it will search this order:

1. Project References
1. Documents Directory (As Configured in Settings)

If the filename starts with http then it will open it in the default web browser.

If the document is already open in a tab, then it will bring that tab to the front.

```c#
   DisplayFile("Shield Pinout.jpg");
   DisplayFile(@"http://www.arcaderestoration.com//gamescreenshot/757/Centipede.png");
```
#### DisplayFile(string p_filename, bool p_openWithOS)
This works the same as the DisplayFile but optionally allows you to specify that you want it to open the file with the default program in the OS.  So if you wanted to use an External PDF viewer you could call it with true for the p_openWithOS parameter.

```c#
   DisplayFile(@"D:\Arcade Docs and Art\Documents\Manuals\Games\C\Centiepede Schematics.pdf", true);
```

#### DisplayMessage(string p_message)
This shows a dialog box with the message displayed in it and requires the user to click OK to continue.

```c#
   DisplayMessage("Connect to Device First");
```

#### DisplayMessage(int p_errorCode, string p_message)
This shows a dialog box with an error code and error message displayed in it and requires the user to click OK to continue.

```c#
   DisplayMessage(-100, "Connect to Device First");
```

#### DisplayMessage(int p_errorCode, string p_message, string p_details)
This shows a dialog box with an error code and error message displayed in it and requires the user to click OK to continue.  The details can be additional information to display along with the error message.

```c#
   DisplayMessage(-100, "Invalid Value Returned from Memory", "Value = " + value);
```
#### DisplayProgress(int p_current, int p_max)
This sets the progress bar in the main interface to the correct percentage based on the values passed in.  This is useful for indicating progress in long script.

```c#
   DisplayProgress(1, 4);
```
When done you should set the progress to 0,0 to clear the progress bar.

```c#
   DisplayProgress(0, 0);
```

#### DisplayStatusMessage(string p_message)
This displays the message on the status bar at the bottom of the main interface.
```c#
   DisplayStatusMessage("Starting Memory test...");
```

#### DumpMemory(int p_startAddress, int p_length, bool p_saveDump)
This opens up the Memory Dump page (if it's not open) and then performs a memory dump.  If you pass true into p_saveDump it will save a copy of the memory dump in the Dump File directory (as configured in settings).

```c#
   DumpMemory(0, 1024, false);
```
#### KeepProcessingTests()
This checks to see if the User has clicked the "Stop Scripts" button.  If this returns a value of **false** then you should stop processing.  If you're doing a lot of work (say a loop) then you should add this check to give your scripts the ability to be canceled.

```C#
   if (KeepProcessingTests() == false)
   {
      AbortTests();
      return;
   }
```


#### LogMessage(string p_errorMessage)
Logs a message in the Execution Log.

```c#
   LogMessage("RAM Test Starting...");
```

#### LogMessage(int p_errorCode, string p_errorMessage)
Logs an erorr code and a message in the Execution Log.

```c#
   LogMessage(-100, "RAM test failed");
```

#### LogMessage(int p_errorCode, string p_errorMessage, string p_extendedErrorInformation)
Logs an error code, a message and any extended information you want in the Execution Log.

```c#
   LogMessage(-100, "Invalid Value Returned from Memory", "Value = " + value);
```

#### PauseTest()
This will pause the current test being run until the user presses F5 to continue the test or F6 to stop all tests.  If this returns a value of **false** then you should stop processing.

```c#
   if (PauseTest() == false)
   {
      AbortTests();
      return;
   }
```



