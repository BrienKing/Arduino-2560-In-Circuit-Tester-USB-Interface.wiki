The memory dump page is where you can get a look at the raw data from RAM, ROM or really any address range the CPU is capable of seeing.

You can save dump files and you can view previous dumps.  This is useful for taking snapshots of what is in memory and in the future there will be a feature for comparing multiple snapshots.

Enter your address in either decimal or hex (0xVVVVV) and then how many bytes in either decimal or hex that you want to read from the device.  Once the read is complete it will display all the hex values and the ASCII equivalent representation.

Using the filter row on the grid you can search for specific hex values in a column, a specific address, or a specific ASCII value.

If you save the memory dump, you can enter in what ever comments you want in the comments box and those will saved with the dumped memory.

[[https://github.com/BrienKing/Arduino-2560-In-Circuit-Tester-USB-Interface/blob/master/Documentation/ScreenShots/Memory%20Dump.png]]

In the Highlight Bytes box you can enter 2 digit hex values that you want highlighted in the grid below it.  It will cycle through 4 colors.  Each value should be separated by a comma (,). If you double click on a cell in the grid, it will add that value to the Highlight list automatically.

If you click on a cell in the grid it will show you what Address that byte is at and what it's hex, decimal and binary values are.

Below that is the CRC32 and SHA1 calculations of the entire memory dump.

New in Version 1.1.0.2 is the ability to run Utilities against what has been dumped.  The Utilities are configured in the Settings under General.

[[https://github.com/BrienKing/Arduino-2560-In-Circuit-Tester-USB-Interface/blob/master/Documentation/ScreenShots/Memory%20Dump%202.png]]

Command Line Parameters
{0} --list --addr:0x{1:x}

Example using the YAZD Z80 Dissassembler found here https://github.com/toptensoftware/yazd/blob/master/yazd.md
[[https://github.com/BrienKing/Arduino-2560-In-Circuit-Tester-USB-Interface/blob/master/Documentation/ScreenShots/Settings%20Utilities.png]]

