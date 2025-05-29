# PDP-12 Diagnostic Program Listing
This document outlines most/all of the official PDP-12 MAINDEC diagnostic programs that are relevant to UMD’s specific PDP-12.  For each program, a basic description is provided along with the following information:
* Full MAINDEC program identifier
* Full MAINDEC program documentation identifier
* Which DIAL diagnostic tape contains the program (Basic or Option)
* File name on the DIAL diagnostic tape
* Load address(es)
* Program options; e.g., those set using right switches.

Most of these programs are present on one of the official DEC DIAL diagnostic tapes: `MAINDEC-12-D7AC-U0`, the basic diagnostic tape, or `MAINDEC-12-xxxx-U0`, the option diagnostic tape. For programs not present on either, a paper tape image that can be loaded using the BIN loader or RIM loader can be found under `Diagnostics` in our `UMDLARS/PDP12_Programs` github repository; each images is inside a subdirectory named using each program’s `MAINDEC` identifier.

Upon encountering an error, most tests will either halt and/or print an error message to the TTY. Tests that behave differently have appropriate notes. However, this document does not extensively cover what causes specific errors. You will need to reference the official DEC documentation for such information. Copies of the official documentation for most tests are located under `Diagnostics` in our `PDP12_Programs` github repo; each document is inside a subdirectory named using each document’s `MAINDEC` identifier.


