Use an XDS110. You can get one from the CC1312R1 Launchpad by removing the series of jumpers.

# Step1:Power on BeagleDust through the CR2032 or External 3--3.7V battery.

(there won't be a LED indicator cause its controlled by CC1310 throug DIO_27)


# Step2:Connect XDS110 to BeagleDust through the cJTAG port.

(TMS,TCK,GND three signals are enough for cJTAG.)

You can see the pin numbers at http://www.tag-connect.com/Materials/TC2030-IDC.pdf.
* 2 - TMS
* 4 - TCK
* 5 - GND

# Step3:Create a new CCS project in CCS, then select the correct Emulator and target.

(Connection emulaor is "XDS110";Board or Device is "CC1310F128" )

# Step4:You may Include and import all your desired files in CCS.

(may just use TI's goverment sample codes for CC1310 to test.)

# Step5:Build your CCS project and there will be a ".out" file in the Debug folder.

(may just use TI's goverment sample codes and images to test. And ofcaurse you can debug and emulate your code in CCS)

# Step6:Open your "SmartRF Flash Programmer 2" and find your ".out" file generated in Stpe5.

(Select: Erase-->Program-->Verify; and flash your ".out" file into CC1310F128)
	Note: if the JTAG or program IF showed "locked" in "Programmer 2"
	-->just excuate "foreced mass erase"-->and remember: disable the "disconnect after action finished."

```
Success connection print out lines in CCS 8.2 with XDS110 emulator tool.
******************************************************************************
[Start: Texas Instruments XDS110 USB Debug Probe_0]

Execute the command:

%ccs_base%/common/uscif/dbgjtag -f %boarddatafile% -rv -o -S integrity

[Result]


-----[Print the board config pathname(s)]------------------------------------

C:\Users\Jack\AppData\Local\TEXASI~1\CCS\
    ti\0\0\BrdDat\testBoard.dat

-----[Print the reset-command software log-file]-----------------------------

This utility has selected a 100- or 510-class product.
This utility will load the adapter 'jioxds110.dll'.
The library build date was 'May 30 2018'.
The library build time was '23:03:35'.
The library package version is '8.0.27.9'.
The library component version is '35.35.0.0'.
The controller does not use a programmable FPGA.
The controller has a version number of '5' (0x00000005).
The controller has an insertion length of '0' (0x00000000).
This utility will attempt to reset the controller.
This utility has successfully reset the controller.

-----[Print the reset-command hardware log-file]-----------------------------

The scan-path will be reset by toggling the JTAG TRST signal.
The controller is the XDS110 with USB interface.
The link from controller to target is direct (without cable).
The software is configured for XDS110 features.
The controller cannot monitor the value on the EMU[0] pin.
The controller cannot monitor the value on the EMU[1] pin.
The controller cannot control the timing on output pins.
The controller cannot control the timing on input pins.
The scan-path link-delay has been set to exactly '0' (0x0000).

-----[Perform the Integrity scan-test on the JTAG IR]------------------------

This test will use blocks of 64 32-bit words.
This test will be applied just once.

Do a test using 0xFFFFFFFF.
Scan tests: 1, skipped: 0, failed: 0
Do a test using 0x00000000.
Scan tests: 2, skipped: 0, failed: 0
Do a test using 0xFE03E0E2.
Scan tests: 3, skipped: 0, failed: 0
Do a test using 0x01FC1F1D.
Scan tests: 4, skipped: 0, failed: 0
Do a test using 0x5533CCAA.
Scan tests: 5, skipped: 0, failed: 0
Do a test using 0xAACC3355.
Scan tests: 6, skipped: 0, failed: 0
All of the values were scanned correctly.

The JTAG IR Integrity scan-test has succeeded.

-----[Perform the Integrity scan-test on the JTAG DR]------------------------

This test will use blocks of 64 32-bit words.
This test will be applied just once.

Do a test using 0xFFFFFFFF.
Scan tests: 1, skipped: 0, failed: 0
Do a test using 0x00000000.
Scan tests: 2, skipped: 0, failed: 0
Do a test using 0xFE03E0E2.
Scan tests: 3, skipped: 0, failed: 0
Do a test using 0x01FC1F1D.
Scan tests: 4, skipped: 0, failed: 0
Do a test using 0x5533CCAA.
Scan tests: 5, skipped: 0, failed: 0
Do a test using 0xAACC3355.
Scan tests: 6, skipped: 0, failed: 0
All of the values were scanned correctly.

The JTAG DR Integrity scan-test has succeeded.

[End: Texas Instruments XDS110 USB Debug Probe_0]
**************************************************************************
```