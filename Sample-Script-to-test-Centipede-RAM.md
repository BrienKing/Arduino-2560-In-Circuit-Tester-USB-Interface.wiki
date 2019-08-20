This Script has a dependency on the SimpleRamCheck script.

```C#
///////////////////////////////////////////////
// RAM Test will test from 0 to 0x400.
//
// The RAM is a pair of 2114 RAM which are 1Kx4 each
//
// RAM H2 is for Bits 0 - 3 (0x00 - 0x0F)
// RAM F2 is for Bits 4 - 7 (0x10 - 0xF0)
//
// See Sheet 1B of the Schematics
///////////////////////////////////////////////
public override void StartTest()
{
    byte[] memoryBuffer = null;
    int count = 0;

    if (Tester == null)
    {
        DisplayMessage("Connect to Device First");
        AbortTests();
        return;
    }

    DisplayStatusMessage("Starting RAM test...");
    DisplayProgress(0,0);

    // If we pass the simple test (all bits off, all bits on) then we don't need to test any more.
    if (CheckRamSimple(0, 0x400))
    {
        DisplayStatusMessage("RAM Check Complete");
        DisplayMessage("RAM Test Complete");
        return;
    }

    DisplayStatusMessage("Checking RAM H2...");
    // We didn't pass the simple test so let's figure out which RAM is the bad one.
    // This test will turn all the lower bits on and verify that when it reads the RAM all the bits are on.
    if (Tester.VerifyMemory(0, 1024, 0x0f) != "")
    {
        DisplayMessage("RAM at H2 is bad!");
    }

    DisplayStatusMessage("Checking RAM F2...");
    // This test will turn all the upper bits on and verify that when it reads the RAM all the bits are on.
    if (Tester.VerifyMemory(0, 0x400, 0xf0) != "")
    {
        DisplayMessage("RAM at F2 is bad!");
    }

    DisplayStatusMessage("Checking for Stuck bits in RAM...");

    // Check for Stuck Bits of the RAM
    Tester.WriteMemory(0, 0x400, 00);
    memoryBuffer = Tester.ReadMemory(0, 0x400);
    if (memoryBuffer == null)
    {
        DisplayMessage("Failed to Read Memory");
        return;
    }
    
    foreach(byte mem in memoryBuffer)
    {
        count++;
        DisplayProgress(count, memoryBuffer.Length);

        // One of the bits is stuck on, so we need to see if it's in H2 or F2
        if (mem != 0)
        { 
            if ((mem & 0x0f) <= 0x0f)
            {
                DisplayMessage("RAM at H2 is bad");
                return;
            }
            else if ((mem & 0xf0) > 0x0f)
            {
                DisplayMessage("RAM at F2 is bad");
                return;
            }
        }
    }

    DisplayStatusMessage("RAM Check Complete");
    DisplayProgress(0,0);
    DisplayMessage("RAM Test Complete");
}
//#\Generic\Simple RAM check#//

```