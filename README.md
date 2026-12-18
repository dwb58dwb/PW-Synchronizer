PW SYNCHRONIZER
Release 1.0.0

PURPOSE
PW Synchronizer resizes eligible running 64-bit Interlude PWI client
windows so each uses the full Windows work area.

SUPPORTED APPLICATION
ElementClient_64.exe

HOW TO USE
1. Start your PWI client or clients.
2. Run PW Synchronizer.exe.
3. Review the report on your Windows Desktop:
   PW_Synchronizer_Report.txt

WHAT IT DOES
- Finds eligible running ElementClient_64 processes.
- Resizes each usable client window to the Windows work area.
- Positions the resized windows at the work area's top-left origin.
- Does not tile or divide the screen. Multiple clients overlap.

LIMITATIONS
- A client without a usable main window may be skipped.
- Results depend on the Windows display and work-area configuration.
- The application was tested on Windows 11 x64 with two clients.

REQUIREMENTS
Windows x64. The application is published as a self-contained
single-file executable; a separate .NET installation is not required.

SAFETY AND DISTRIBUTION
This release is not digitally signed.
Verify the SHA-256 hash using the included instructions before running.
Only obtain the executable from a source you trust.

This utility is provided as-is. It is not affiliated with or endorsed
by the game publisher.
