Arvus

Motion blur for your gaming clips.

Download for Windows

Arvus editor

Drop your clips, pick how much blur you want and export. Arvus uses Blur by f0e to do the actual blurring and gives it a simpler interface with a video preview.

Features
Preview: runs 2 seconds of your clip through Blur and loops them, so you can check the result before exporting.
Four styles: from light to extreme, or set the exact amount.
Several clips at once: add as many as you want and export them in one go.
Blur's settings: weighting, interpolation, deduplication, codec, GPU and color filters.
Your originals stay untouched: each export is a new file ending in _blur.
Install

You need Windows 10 or 11 (64-bit).

Install Blur. It's free, and Arvus finds it on its own.
Download Arvus.zip from Releases and unzip it.
Open Arvus.exe. There is nothing else to install.

Windows may show a SmartScreen warning because the app isn't signed. Click More info, then Run anyway.

How to use it
Drop your clips into the window.
Choose a style: Suave, Medio, Fuerte or Extremo (light to extreme).
Click Con blur to preview it.
Click Blurear to export.

The interface is in Spanish for now.

Arvus settings

Open Configuración for the rest of the options. Hover over a name to see what it does.

Shortcuts
Key    Action
Space    Play or pause
B    Switch between original and blurred
← →    Move 1 second
Shift + ← →    Move 1 frame
Ctrl + O    Add clips
Delete    Remove the clip from the list
Esc    Close settings
Something not working?
Arvus can't find Blur: click Ya lo tengo and choose blur-cli.exe in the folder where you installed it.
The blur is barely visible: raise Interpolación. Without extra frames there is little to blend.
A clip fails: hover over its thumbnail to see why. The full log is in %APPDATA%\Arvus\ultimo-error.txt.
Build

Arvus is C++ with Direct2D and has no external dependencies. It builds on Linux with MinGW-w64:

sh
sudo apt install g++-mingw-w64-x86-64
sh build.sh

The result is out/Arvus.exe.

Credits
Blur by f0e (GPL-3.0). Arvus runs it as a separate program and doesn't include it.
Outfit font (OFL).
