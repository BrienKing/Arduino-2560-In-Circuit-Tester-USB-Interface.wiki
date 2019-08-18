The following is list of commands supported by the In Circuit Tester USB Interface.

### **cpu:[cpu name]**

Sets the ICT into the mode for the CPU of the board you're working on.

**cpu name** can be one of the following:
* 6502 
* 6502cm 
* Z80
* 6809
* 8088
* 68000

_Example:_
cpu:6502cm

Sets the CPU to 6520 (Clock Mastered version) 

### **rm:[address],[length]**
Read Memory Command

**address** this is the address that you want to start reading at.  You can pass it in as either a decimal number or a hex number in the format of 0x<hex value>.

**length** this it the length in bytes to read.

_Example:_
rm:0,1024

Reads the first 1K of memory starting at address 0.

### **wm:[address],[length],[value]**
Write Memory Command

**address** this is the address that you want to start writing at.  You can pass it in as either a decimal number or a hex number in the format of 0x<hex value>.

**length** this it the length in bytes to write.

**value** this is the value to write to memory

_Example:_
wm:0,1024,0xff

Writes 0xff to the first 1K of memory starting at address 0.

### **vm:[address],[length],[value]**
Verify Memory Command

This will write the value to addresses and read it back to make sure the value was set correctly.

**address** this is the address that you want to start writing at.  You can pass it in as either a decimal number or a hex number in the format of 0x<hex value>.

**length** this it the length in bytes to write.

**value** this is the value to write to memory and then compare against.

_Example:_
vm:0,1024,0xff

Writes 0xff to the first 1K of memory starting at address 0 and reads each byte back to compare it to the value of 0xff.

