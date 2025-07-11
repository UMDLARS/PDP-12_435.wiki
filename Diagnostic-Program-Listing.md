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
#### Basic Information
* Program Product Code:		MAINDEC-8I-D01C-PB
* Documentation Product Code:	MAINDEC-8I-D01C-D
* DIAL LINCtape Type:			Basic
* DIAL LINCtape File Name:		INST1
* Start Address:				0144
* Start MODE:				8-MODE
* Execution Time:			256 Loops/Second

Instruction Test 1 tests the PDP-8 `AND`, `TAD`, and operate group instructions.

Upon starting, this test will halt at address 0146 (MA=0146; PC=0147); press the `CONT` (continue) console switch to continue running the test.
Any further halts indicate that an error has been encountered.

Every 128 loops (0.5 seconds), the TTY bell will ring.
The TTY bell will ring every 128 loops (~0.5 seconds).

#### RSW Configuration
Must be set to 7777.

## Instruction Test 2 (MAINDEC-8I-D02B)
#### Basic Information
* Program Product Code: MAINDEC-8I-D02B-PB
* Documentation Product Code: MAINDEC-8I-D02B-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: INST2
* Start Address: 0201
* Start MODE: 8-MODE
* Execution Time: ~40 Loops/Second (Note: docs state 5 Loops/Second, but this test runs far faster on our machine)

Instruction Test 2 primarily tests the PDP-8 autoindex feature, indirect addressing, and “DCA” instruction.
Additionally, basic testing for the PDP-8 “AND,” “TAD,” “ISZ,” “JMP,” and “JMS” instructions and PDP-8/I interrupts is provided.

Upon starting, this test will run automatically.
Any halts indicate that an error has been encountered.

The TTY bell will ring every 40 loops (~1 second).

## PDP-8 Instruction Test - Part 2A (MAINDEC-08-D01A)
#### Basic Information
* Program Product Code: MAINDEC-08-D01A-PB
* Documentation Product Code: MAINDEC-08-D01A-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: INST2A
* Start Address: 1200
* Start MODE: 8-MODE
* Execution Time: 16 Seconds/Loop

PDP-8 Instruction Test - Part 2A tests the PDP-8 memory reference instructions (`TAD`, `DCA`, etc), operate group instructions (`RAR`, `CMA`, etc), and interrupts.

Upon starting, this test will halt at address 1202 (MA=1202; PC=1203); press the `CONT` (continue) console switch to continue running the test.
Any further halts indicate that an error has been encountered.

"2A" will be printed on the TTY every loop (16 seconds).

#### RSW Configuration
Must be set to 7777.

## PDP-8 Instruction Test Part 2B (MAINDEC-08-D02B)
#### Basic Information
* Program Product Code: MAINDEC-08-D02B-PB
* Documentation Product Code: MAINDEC-08-D02B-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: INST2B
* Start Address: 0200 for the `TAD` section or 2000 for the rotate section.
* Start MODE: 8-MODE
* Execution Time: 1 Second/Loop for the `TAD` section or 3 Seconds/Loop for the rotate section.

PDP-8 Instruction Test Part 2B tests the PDP-8 `TAD` instruction and rotate instructions (`RAL`, `RTL`, `RAR`, and `RTR`).

This program is split into two sections that test the `TAD` instruction and rotate instructions, respectively.
By default, the `TAD` section will loop forever; the rotate section will automatically transition to the `TAD` section on completion.
RSW3 can be set to have the `TAD` section to transition to the rotate section on completion; both sections will loop back into each other.

### Loop Rotate Section Patch
If one desires to loop the rotate section on its own, one of the following patches may be applied to this program (either using the console switches after loading this program or by modifying this program's binary):
* `2133: 4041 -> 5200` (suppress printout)
* `2147: 5750 -> 5200` (don't suppress printout)

#### RSW Configuration
* RSW0: Halt on error.
* RSW1: Scope loop on error.
* RSW2: Print a message to the TTY on error.
* RSW3: Upon finishing the `TAD` tests, transition to the rotate tests.

## Random JMP Test (MAINDEC-08-D04B)
#### Basic Information
* Program Product Code: MAINDEC-08-D04B-PB
* Documentation Product Code: MAINDEC-08-D04B-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: RANJMP
* Start Address: 0200
* Start MODE: 8-MODE
* Execution Time: 7200 Tests/Second (NOTE: a bit less on our machine)

Random JMP Test tests the PDP-8 `JMP` instruction using random source (`JUMP FROM` -- where the `JMP` itself is stored) and destination (`JUMP TO` -- where the `JMP` is jumping to) addresses.

"04" will be printed on the TTY every 72000 loops (~10 seconds).

This test can be configured to use fixed `JUMP TO` and `JUMP FROM` addresses (see RSW configuration).
If fixed addresses are being used, assign the following addresses before starting this test:
* 0114 = desired `JUMP TO` address
* 0115 = desired `JUMP FROM` address
* 0116 = desired `JUMP FROM` address - 1.

#### RSW Configuration
* RSW0: Halt on error.
* RSW2: Use fixed `JUMP FROM` address.
* RSW3: Use fixed `JUMP TO` address.

## Random JMP-JMS Test (MAINDEC-08-D05B)
#### Basic Information
* Program Product Code: MAINDEC-08-D05B-PB
* Documentation Product Code: MAINDEC-08-D05B-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: JMPJMS
* Start Address: 0200
* Start MODE: 8-MODE
* Execution Time: 4726 Tests/Second

Random JMP-JMS Test tests the PDP-8 `JMS` instruction using random source (`JUMP FROM` -- where the `JMP` itself is stored) and destination (`JUMP TO` -- where the `JMP` is jumping to) addresses.
Additionally, `JMP` using a random destination is tested since jumping to a randomly placed `JMS` instruction requires a `JMP` instruction.

"05" will be printed on the TTY every 61000 loops (~14 seconds).

This test can be configured to use fixed `JUMP TO` and `JUMP FROM` addresses (see RSW configuration).
If fixed addresses are being used, assign the following addresses before starting this test:
* 0126 = desired `JUMP TO` address
* 0130 = desired `JUMP FROM` address

#### RSW Configuration
* RSW0: Halt on error.
* RSW2: Use fixed `JUMP FROM` address.
* RSW3: Use fixed `JUMP TO` address.

## Random ISZ Test (MAINDEC-08-D07B)
#### Basic Information
* Program Product Code: MAINDEC-08-D07B-PB
* Documentation Product Code: MAINDEC-08-D07B-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: RANISZ
* Start Address: 0037
* Start MODE: 8-MODE
* Execution Time: 11000 ISZ Operations/Second with RSW9 unset; 3500 with RSW9 set.

Random ISZ Test tests the `ISZ` instruction.
In part 1, an `ISZ` is placed at a random location (`FROM`) and accesses a random location (`TO`) that contain a random value (`OPERAND`); part 2 uses fixed addresses and values to test almost every possible combination of `TO`, `FROM`, and `OPERAND` and may take _days_ to complete.
By default, part 1 will executed; part 2 can be executed by setting RSW11 (see RSW configuration). 

"07" will be printed on the TTY every 32000 ISZ operations (~3 seconds with RSW9=0; ~10 seconds with RSW9=1).

By default, this test will repeatedly test each generated `ISZ` until it skips (overflows its target), which is more thorough, but can take a long time.
This test can be configured to instead only test generated `ISZ` a single time before moving on by setting RSW9 (see RSW configuration).

Part 1 can be configured to use fixed `TO` and `FROM` addresses and `OPERAND` value (see RSW configuration).
If fixed values are being used, assign the following addresses before starting this test:
* 0020 = desired `TO` address
* 0002 = desired `FROM` address
* 0021 = desired `OPERAND` value

#### RSW Configuration
* RSW0: Halt on error.
* RSW1: Suppress TTY error printouts.
* RSW3: Use fixed `FROM` address.
* RSW4: Use fixed `TO` address.
* RSW5: Use fixed `OPERAND` value.
* RSW9: Test each `ISZ` only once.
* RSW11: Perform part 2.

# Basic L-MODE Diagnostics
This section contains information on the diagnostic programs that test LINC instructions. If performing a full diagnostic run, it is suggested to run each diagnostic in order.

## Instruction Test Part 1 (MAINDEC-12-D0BA)
#### Basic Information
* Program Product Code: MAINDEC-12-D0BA-PB
* Documentation Product Code: MAINDEC-12-D0BA-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: CPTST1
* Start Address: START 20
* Start MODE: L-MODE
* Execution Time: 512 Loops/Second

Instruction Test Part 1 tests all LINC-mode instructions excluding those related to I/O (relays, display, analog channels, LINCTape).

Upon starting, this test will halt at address 4022 (MA=4022; PC=4023) and AC will be 0000 (if it is not, there is a hardware fault); press the `CONT` (continue) console switch to continue running the test.
Any further halts indicate that an error has been encountered.

The TTY bell will ring ever 4096 loops (~8 seconds)

#### LSW Configuration:
Must be set to 7777

#### RSW Configuration
Must be set to 7777

#### SENSE Configuration
Must be set to 77

## PDP-12 CP Test 2 (Skip and Data Handling) (MAINDEC-12-D0AB)
#### Basic Information
* Program Product Code: MAINDEC-12-D0AB-PB
* Documentation Product Code: MAINDEC-12-D0AB-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: CPTST2
* Start Address: START 20
* Start MODE: L-MODE
* Execution Time: 512 Loops/Second

NOTE: Our copy of the docs for this test is missing the first page.

PDP-12 CP Test 2 tests skip instructions and instructions which transfer data between locations (e.g., memory->AC, AC->MQ, AC->memory, etc).

The full list of instructions tested is: SKP, SNS, APO, AZE, LZE, SAE, ROL, ROR, QLZ, BCL, BSE, BCO, ADA, SET, SCR, LDH, STA, ADM, XSK, STH, SRO, SHD, LAM, COM, STC

Upon starting, this test will halt at address 0022 (MA=0022; PC=0023) and AC will be 0000 (if it is not, there is a hardware fault); press the `CONT` (continue) console switch to continue running the test.
This test will halt a second time at address 0026 (MA=0026; PC=0027) and AC will be 7777 (if it is not, there is a hardware fault); press the `CONT` console switch again to continue running the test.
Any further halts indicate that an error has been encountered.

The TTY bell will ring every ~26 seconds.

#### SENSE Configuration
* Must be set to 77 -- while the test is running, unset then reset each switch one at time, the test should halt each time a switch is unset.

### PDP-12 CP Test III (MAINDEC-12-D0CB)
#### Basic Information
* Program Product Code: MAINDEC-12-D0CB-PB
* Documentation Product Code: MAINDEC-12-D0CB-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: CPTST3
* Start Address: START 400
* Start MODE: 8-MODE
* Execution Time: 10 Seconds/Loop

PDP-12 CP Test III tests the LINC-mode field switching instructions (`LIF` and `LDF`), the `DJR`, `MUL`, and `ESF` (special functions) instructions, and the interrupt inhibit feature.

Upon starting, the test will automatically begin.
Any halts after starting indicate an error has occurred.

The TTY bell will ring upon the completion of a loop (every ~10 seconds).

#### RSW Configuration
* RSW5: Unset for a PDP-12A system; set for a PDP-12B or PDP-12C. UMD's PDP-12 is a PDP-12A.

## Single-Field Memory Tests
This section contains information on the single-field/4K memory diagnostics.
These tests assume that all other PDP-8 logic is working fine and don't need to be run in any particular order.



### Basic PDP-8, 8/I Memory Checkerboard (MAINDEC-08-D1Ln)
#### Basic Information
* Program Product Code: MAINDEC-08-D1L1-PM (low) and MAINDEC-08-D1L2-PM (high)
* Documentation Product Code: MAINDEC-08-D1L0-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: CBL (low) and CBH (high)
* Start Address: 0005 (low) or 7430 (high)
* Start MODE: 8-MODE
* Execution Time: 3 Seconds/Loop

The Memory Checkerboard test tests for core memory failures by writing a pattern to all tested locations then repeatedly reading each location back, complementing its value, and writing it back.
If values read back are not as expected, the test halts and produces an error printout, indicating a failure.

This test comes in two variants:
* A "low" variant that  resides in lower core and tests all higher locations
* A "high" variant that resides in upper core and tests all lower location.
The final memory page containing the loaders or core resident routines is not tested by either variant.

There is no indicator of loop completion, but each loop lasts about 3 seconds.
On completion of a loop there were be a brief deviation in activity on the console lights and brief louder buzz will be produced by the speaker.

#### RSW Configuration:
The right switches are used to configure what pattern is used.
There are four supported patterns:
* RSW=0100 for standard PDP-8 cores
* RSW=0101 for standard PDP-8/I cores
* RSW=0000 and RSW=0001 for non-standard configurations.
RSW=0101 should be used for the PDP-12

### Memory Address Test (MAINDEC-08-D1Bn)
#### Basic Information
* Program Product Code: MAINDEC-08-D1B1-PM (low) and MAINDEC-08-D1B2-PM (high)
* Documentation Product Code: MAINDEC-08-D1B0-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: ADDRSLO (low) and ADDRSHI (high)
* Start Address: 0004 (low) or 7400 (high)
* Start MODE: 8-MODE
* Execution Time: 3.5 Seconds/Loop

The Memory Address Test tests memory addressing by writing each location's address to itself then reading back the value and checking for correctness.
If the correct value (the location's address) is not read, the test will produce an error printout (and optionally halt).

This test comes in two variants:
* A "low" variant that  resides in lower core and tests all higher locations
* A "high" variant that resides in upper core and tests all lower location.
The final memory page containing the loaders or core resident routines is not tested by either variant.

"11" will be printed to the TTY every 96 loops (~28 seconds).

#### RSW Configuration
* RSW0: Halt on error

### PDP-8 Memory Power On/Off Test
#### Basic Information
* Program Product Code: MAINDEC-08-D1AC-PB
* Documentation Product Code: MAINDEC-08-D1AC-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: ONOFF
* Start Address: 0014 and 0001 (see instruction below)
* Start MODE: 8-MODE
* Execution Time: 1 Millisecond/Loop

PDP-8 Memory Power On/Off Test tests whether a system's core memory retains its contents after a power loss.

This test should first be started at address 0014 and will halt at address 0042.
The test may then be started again, but this time at address 0001, and should loop into eternity.
If it does halt after starting at address 0001 at this point, something is not functioning correctly.
While this loop is running, power off the PDP-12 then turn it back on and restart the test at address 0001 again.
The test should, once again, loop into eternity.
If it does not and halts, some memory contents were lost as a result of turning the machine off.

NOTE: For UMD's PDP-12, this will always fail if run on the 24K memory expansion, as it uses some form of volatile memory that doesn't hold its contents when power is cut.

## Extended Memory Tests
This section includes information on extended memory tests.
These tests assume that other logic is functioning correctly, and, of course, that extended memory is installed.
It's also probably a good idea to run the basic/4K memory tests prior to running these as well.

### PDP-8, 8I, 8S Extended Memory Control
#### Basic Information
* Program Product Code: MAINDEC-08-D1GD-PB
* Documentation Product Code: MAINDEC-08-D1GD-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: EXTMC
* Start Address: 0200
* Start MODE: 8-MODE
* Execution Time: "it depends" (5.5 Minutes/Loop if testing 32K)

The Extended Memory Control test tests whether a system's extended memory control logic is functioning.
This includes testing whether the field switching instructions function, whether the extended fields are accessible, whether autoindexing functions in all fields, and whether interrupts function as intended.

The test will loop forever until an error occurs, at which an error printout will be produced and the machine will halt.

The TTY bell will ring after each loop completion.

#### Change Order
The following modifications must be made to fix a bug in the interrupt inhibit test's error detection:
* 1305: 5312 -> 5010
* 1313: 5307 -> 5005
TODO: Integrate this in our test tooling

#### RSW Configuration
* RSW8=1 for PDP-8/I (and PDP-12); =0 otherwise
* RSW9-11: Number of extended memory fields, must be set to the number of extra fields physically installed, otherwise the test will fail.

For UMD's PDP-12, RSW must be set to 0017.

### PDP-8, 8/I Extended Memory Checkerboard (MAINDEC-08-D1EB)
#### Basic Information
* Program Product Code: MAINDEC-08-D1EB-PB
* Documentation Product Code: MAINDEC-08-D1EB-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: EXTCB
* Start Address: 0200, 207 for restart
* Start MODE: 8-MODE
* Execution Time: "it depends" (30 seconds to 30 minutes, literally)

TODO: Newer version D1EC

The Extended Memory Checkerboard test is similar to the previous Memory Checkerboard test; it writes a pattern to all locations in memory, reads each word back and complements them, writes the complemented word back 31 times.
If a word doesn't read back as expected, the test will produce an error printout.
There are four separate tests/patterns that this test will use (which are tested can be controlled by RSW).

Upon starting the test, a prompt will be printed to the TTY asking the user for the range of memory fields to be tested.
The test expects a response of format `MIN,MAX` or `MAX,MIN`, which `MIN` is the lowest memory field to be tested and `MAX` is highest field to be tested, inclusive.
The field numbers range from 0 to 7, as usual.
E.g., entering `0,3` or `3,0` would result in memory fields 0, 1, 2, and 3 being tested.
A single fields can be tested by entering the same value for `MIN` and `MAX`, e.g., entering `3,3` would test only memory field 3.
The range may include the field containing the program (the program will automatically relocate itself as needed), but the field containing the program cannot be the _only_ field being tested.
Once the field range has been entered, hit Enter/Return.
You will now be prompted to setup the SR ("SETUP SR," this the RSW on a PDP-12).
After setting RSW as desired, hit Enter/Return again to begin the test.

Test runtime will depend on your requirements and configuration.
Performing a complete run on a 32K system where all tests are run 8 times, with each run executing the program out of some field and testing every other field, will take about 30 minutes.
Testing just a single field will take about 30 seconds.

#### RSW Configuration
* RSW0: Halt on error
* RSW1: Inhibit error printout
* RSW2: TTY bell on error
* RSW3-6: Enable test 1 to 4 (all zero also enables all tests)
* RSW7: Inhibit program relocation

### Extended Memory Control (PDP-12) (MAINDEC-12-D1AC)
#### Basic Information
* Program Product Code: MAINDEC-12-D1AC-PB
* Documentation Product Code: MAINDEC-12-D1AC-D
* DIAL LINCtape Type: Basic
* DIAL LINCtape File Name: EXTMC12
* Start Address: START 20
* Start MODE: 8-MODE
* Execution Time: "it depends" (~1.5 minutes on UMD's PDP-12 w/ 32K of core)

The Extended Memory Control (PDP-12) test tests extended memory field controls, access to extended fields, execution in extended fields, auto-indexing in extended fields, interrupt trapping, and non-existent memory handling.

Upon starting the test, it will being running automatically.
Any halts indicate a failure has occurred.

A TTY printout containing the current number of passed looped will plus a bell ring will be produced after each completed loop (ever ~1.5 minutes).

#### RSW Configuration
* RSW0: Suppress error halt
* RSW1: Suppress error prinout
* RSW2: Scope loop on failing test
* RSW3: Scope loop on non-failing test
* RSW5: Inhibit TTY bell
* RSW6: Inhibit pass counter
* RSW8-11: The number of extra 4K fields installed (must be at least one and equal to the number of physical fields installed)

RSW8-11 must be 111 (7) on UMD's PDP-12.

