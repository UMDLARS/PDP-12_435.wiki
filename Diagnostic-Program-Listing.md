# Introduction
This document outlines most/all of the official PDP-12 MAINDEC diagnostic programs that are relevant to UMD’s specific PDP-12.  For each program, a basic description is provided along with the following information:
* Full MAINDEC program identifier
* Full MAINDEC program documentation identifier
* Which DIAL diagnostic tape contains the program (Basic or Option)
* File name on the DIAL diagnostic tape
* Load address(es)
* Program options; e.g., those set using right switches.

Most of these programs are present on one of the official DEC DIAL diagnostic tapes: `MAINDEC-12-D7AC-U0`, the basic diagnostic tape, or `MAINDEC-12-xxxx-U0`, the option diagnostic tape. For programs not present on either, a paper tape image that can be loaded using the BIN loader or RIM loader can be found under `Diagnostics` in our `UMDLARS/PDP12_Programs` github repository; each images is inside a subdirectory named using each program’s `MAINDEC` identifier.

Upon encountering an error, most tests will either halt and/or print an error message to the TTY. Tests that behave differently have appropriate notes. However, this document does not extensively cover what causes specific errors. You will need to reference the official DEC documentation for such information. Copies of the official documentation for most tests are located under `Diagnostics` in our `PDP12_Programs` github repo; each document is inside a subdirectory named using each document’s `MAINDEC` identifier.

# Loading Diagnostics
The diagnostic programs can be loaded either using a LAP6-DIAL diagnostic LINCtape or manually sending paper tape images to the RIM or BIN loader. Loading from a LINCtape is faster and easier using the paper tape method, and is the preferred method. Using paper tape may be required if the TC12 and/or TU55 transports are not working for whatever reason, or if a program is only available as a paper tape image.

## Loading LAP6-DIAL
1. Mount a LAP6-DIAL diagnostic LINCtape on a transport designated Unit 0
    - Use a `MAINDEC-12-D7An-U0` tape for tests involving the main CPU, MEM, TC12, KW12, VR12, AD (analog-to-digital converter), Relays, and TTY/ASR33.
    - Use a `MAINDEC-12-xxxx-U0` tape for all other tests
2. Set `WRITE ENABLE` and `REMOTE` on tape unit 0.
3. Turn ANALOG CHANNEL knobs 3 and 7 fully clockwise.
4. Turn on the VR12 display by turning the BRIGHTNESS knob counterclockwise
5. Set LEFT SWITCHES to 0701
6. Set RIGHT SWITCHES to 7300
7. Set MODE to LINC
8. Press I/O PRESET
9. Press DO – unit 0 will begin moving
10. Once unit 0 has stopped moving and ACCUMULATOR equals 0, press START 20
11. LAP6-DIAL will now be running and can take keyboard/TTY input (i.e., through minicom). The LAP6-DIAL editor should be displayed on the VR12 with a line number and cursor displayed toward the top.

## Loading Diagnostics Using LAP6-DIAL
The Load Binary command in LAP6-DIAL can be used to load diagnostic programs:
1. Enter command mode in LAP6-DIAL by entering CTRL-J with the editor cursor positioned at the start of a new line (as will be the case when first booting). The cursor will move from the editor area down toward the bottom of the screen.
2. Setup the console switches as required by the diagnostic being tested.
3. Type `LO TESTNAME,0`, where `TESTNAME` is the file name of the test being loaded, then press Enter/Return.
    - A directory listing can be printed to the TTY using the `PX` command.
4. LINCtape transport unit 0 will begin moving. Once the diagnostic program has been loaded, it will either immediately begin running or the machine will halt.
5. If the machine halts, begin execution of the program manually by starting execution at the appropriate start address.

## Loading Diagnostics Using The BIN or RIM Loader
The RIM or BIN loader can be used to load diagnostic programs:
1. Start the RIM or BIN loader.
    - If using the BIN loader, make sure RSW0 is set.
    - If able to use the LAP6-DIAL diagnostic LINCtapes, the RIM and BIN loaders are available as binary programs named `RIMLDR` and `BINLDR`, respectively, which may be loaded using the `LO` command.
    - Otherwise, manually enter and start the RIM loader using the console switches. If the BIN loader is needed, load it using the RIM loader.
2. Send the diagnostic program paper tape image through minicom.
    - Paper tape images for the diagnostic programs are available in our `PDP-12_Tools` repo under `Diagnostics`.
3. Setup the console switches as required by the diagnostic being tested.
4. Press I/O PRESET.
6. Press the appropriate START switch (START 20 / START 400 / START LS).

# Diagnostic Order
This document splits the diagnostic programs into several categories. Each category contains diagnostics that test similar features or form dependency chains. The categories were created based on information present in DEC documentation and “what I thought made sense.” If all of the diagnostics are being run, we suggest running them in order by category:
1. Basic 8-MODE Diagnostics
2. Basic LINC-MODE Diagnostics
3. Misc MEM Diagnostics
4. Extended MEM Diagnostics
5. Extra CP/MEM Diagnostics
6. Any peripheral diagnostics being tested

Additionally, each category’s section will have suggestions on ordering for their individual diagnostics.


# Basic 8-MODE Diagnostics
This section contains information on the diagnostic programs that test PDP-8 instructions. If performing a full diagnostic run, it is suggested to run each diagnostic in order.

## Instruction Test 1 (`MAINDEC-8I-D01C`)
Instruction Test 1 tests the PDP-8 `AND`, `TAD`, and operate group instructions.

Upon starting, this test will halt at address 0146 (MA=0146; PC=0147); press the `CONT` (continue) console switch to continue running the test.
Any further halts indicate that an error has been encountered.

Every 128 loops (0.5 seconds), the TTY bell will ring.

Basic Information:
* Program Product Code:		MAINDEC-8I-D01C-PB
* Documentation Product Code:	MAINDEC-8I-D01C-D
* DIAL LINCtape Type:			Basic
* DIAL LINCtape File Name:		INST1
* Start Address:				0144
* Start MODE:				8-MODE
* Execution Time:			256 Loops/Second

RSW Configuration:
Must be set to 7777

## Instruction Test 2 (MAINDEC-8I-D02B)
Instruction Test 2 primarily tests the PDP-8 autoindex feature, indirect addressing, and “DCA” instruction.
Additionally, basic testing for the PDP-8 “AND,” “TAD,” “ISZ,” “JMP,” and “JMS” instructions and PDP-8/I interrupts is provided.

Upon starting, this test will run automatically.
Any halts indicate that an error has been encountered.

Every 40 loops (~1 second), the TTY bell will ring.

Basic Information:
* Program Product Code: MAINDEC-8I-D02B-PB
* Documentation Product Code: MAINDEC-8I-D02B-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: INST2
* Start Address: 0201
* Start MODE: 8-MODE
* Execution Time: ~40 Loops/Second (Note: docs state 5 Loops/Second, but this test runs far faster on our machine)

## PDP-8 Instruction Test - Part 2A (MAINDEC-08-D01A)
 PDP-8 Instruction Test - Part 2A tests the PDP-8 memory reference instructions (`TAD`, `DCA`, etc), operate group instructions (`RAR`, `CMA`, etc), and interrupts.

Upon starting, this test will halt at address 1202 (MA=1202; PC=1203); press the `CONT` (continue) console switch to continue running the test.
Any further halts indicate that an error has been encountered.

Every loop (16 seconds), "2A" will be printed to the TTY.

Basic Information:
* Program Product Code: MAINDEC-08-D01A-PB
* Documentation Product Code: MAINDEC-08-D01A-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: INST2A
* Start Address: 1200
* Start MODE: 8-MODE
* Execution Time: 16 Seconds/Loop

RSW Configuration:
Must be set to 7777.

## PDP-8 Instruction Test Part 2B (MAINDEC-08-D02B)
PDP-8 Instruction Test Part 2B tests the PDP-8 `TAD` instruction and rotate instructions (`RAL`, `RTL`, `RAR`, and `RTR`).

This program is split into two sections that test the `TAD` instruction and rotate instructions, respectively.
By default, the `TAD` section will loop forever; the rotate section will automatically transition to the `TAD` section on completion.
RSW3 can be set to have the `TAD` section to transition to the rotate section on completion; both sections will loop back into each other.

If one desires to loop the rotate section on its own, one of the following patches may be applied to this program (either using the console switches after loading this program or by modifying this program's binary):
* `2133: 4041 -> 5200` (suppress printout)
* `2147: 5750 -> 5200` (don't suppress printout)

Basic Information:
* Program Product Code: MAINDEC-08-D02B-PB
* Documentation Product Code: MAINDEC-08-D02B-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: INST2B
* Start Address: 0200 for the `TAD` section or 2000 for the rotate section.
* Start MODE: 8-MODE
* Execution Time: 1 Second/Loop for the `TAD` section or 3 Seconds/Loop for the rotate section.

RSW Configuration:
* RSW0: Halt on error.
* RSW1: Scope loop on error.
* RSW2: Print a message to the TTY on error.
* RSW3: Upon finishing the `TAD` tests, transition to the rotate tests.

## Random JMP Test (MAINDEC-08-D04B)
Random JMP Test tests the PDP-8 `JMP` instruction using random source (`JUMP FROM` -- where the `JMP` itself is stored) and destination (`JUMP TO` -- where the `JMP` is jumping to) addresses.

Every 72000 loops (~10 seconds), "04" will be printed to the TTY.

This test can be configured to use fixed `JUMP TO` and `JUMP FROM` addresses (see RSW configuration).
If fixed addresses are being used, assign the following addresses using the console switches before beginning the test:
* 0114 = desired `JUMP TO` address
* 0115 = desired `JUMP FROM` address
* 0116 = desired `JUMP FROM` address - 1.

Basic Information:
* Program Product Code: MAINDEC-08-D04B-PB
* Documentation Product Code: MAINDEC-08-D04B-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: RANJMP
* Start Address: 0200
* Start MODE: 8-MODE
* Execution Time: 7200 Tests/Second (NOTE: a bit less on our machine)

RSW Configuration:
* RSW0: Halt on error.
* RSW2: Use fixed `JUMP FROM` address.
* RSW3: Use fixed `JUMP TO` address.

## Random JMP-JMS Test (MAINDEC-08-D05B)
Random JMP-JMS Test tests the PDP-8 `JMS` instruction using random source (`JUMP FROM` -- where the `JMP` itself is stored) and destination (`JUMP TO` -- where the `JMP` is jumping to) addresses.
Additionally, `JMP` using a random destination is tested since jumping to a randomly placed `JMS` instruction requires a `JMP` instruction.

Every 61000 loops (~14 seconds), "05" will be printed to the TTY.

This test can be configured to use fixed `JUMP TO` and `JUMP FROM` addresses (see RSW configuration).
If fixed addresses are being used, assign the following addresses using the console switches before beginning the test:
* 0126 = desired `JUMP TO` address
* 0130 = desired `JUMP FROM` address

Basic Information:
* Program Product Code: MAINDEC-08-D05B-PB
* Documentation Product Code: MAINDEC-08-D05B-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: JMPJMS
* Start Address: 0200
* Start MODE: 8-MODE
* Execution Time: 4726 Tests/Second

RSW Configuration:
* RSW0: Halt on error.
* RSW2: Use fixed `JUMP FROM` address.
* RSW3: Use fixed `JUMP TO` address.
