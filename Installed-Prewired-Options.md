# Introduction
The PDP-12 supports a number of "prewired" options. These are optional features that can be added by simply installing the appropriate flip chips; the backplane is already wired for these feature, prewired one might say.
These options could be added when purchasing the machine or added later on.

This document lists which prewired options, listed by PDP-12 Maintenance Manual Volume 1 Chapter 7, PDP-12 #435 does and does not have installed, and what the relevant flip chips are.

# Installed
The following prewired options are/were installed in PDP-12 #435:
* DP12-B: 110-100000 baud asynchronous modem interface.
* KE12: Extended arithmetic element -- provides multiply, divide, 25-bit logical/arithmetic shift, and normalize instructions.
* KW12-A: Real/variable time clock.
* MC12: Extended memory support.
* TC12-F: TC12 extension that allows reading DECTapes with appropriate software.

## Asynchronous Modem Interface (DP12-B)
Relevant Flip-Chips:
* M09 - M706
* M10 - M707
* N03 - G700YA or W076 or M850
* N09 - M706
* N10 - M707
* N11 - M405
* N12 - M216

Note: Our DP12-B was replaced with a modern serial card.

## 8 Tape Control (TC12-F)
Relevant Flip-Chips:
* C32 - M216
* C33 - M216

Note: Our TC12-F appear to have been added in more recent times (possibly by accident).