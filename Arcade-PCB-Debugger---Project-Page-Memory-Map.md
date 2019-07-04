The Memory Map tab on the project page lists what the current memory map for the game is.  You can edit it as you see fit.  It is initially populated from information from MAME so it might not be the most user friendly information.

You can use it as a reference or you can access through test scripts.

For example:
```C#
 foreach(var item in Project.MemoryMap)
  {
      DisplayMessage(item.StartAddress.ToString() + " - " + item.EndAddress.ToString() + " : " + item.Description);
  }
```
### Memory Area
This groups the memory map entry by what it's primarily used for.  Either an address space or a ROM.  The distinction is made to make it easier to process ROM areas.  This is arbitrary and you can put what ever you want in there.

### Start Address
This is the starting address of the Memory Map entry in decimal.

### End Address
This is the ending address of the Memory Map entry in decimal.  There is no error checking to make sure you have the Start and End addresses correct.

### Address Length
This is the number of bytes that the address space occupies and is automatically calculated based on the Start and End Address.

### Description
This is a description of the address space is used for.

### Map Type
The map type is used to describe whether the address space can be read from, written to, or what it's purpose is (RAM, ROM).  In the case of ROMS, it tells you what function they are used for (Proms, gfx = Graphics, maincpu = Code, etc...)

### Memory Type
Memory Type is from MAME and tells you whether it's specific to this game or shares information with another game.  For the ROMS it should tell you the board location for that ROM.

[[https://github.com/BrienKing/Arduino-2560-In-Circuit-Tester-USB-Interface/blob/master/Documentation/ScreenShots/Project%20Page%20Memory%20Map.png]]