# Initial Setup

1. Install Ghidra
2. Get a copy of the FTL files you wish to examine
   - **Steam**
      - **Windows Version**
         - Old windows version is no longer fetchable, you'll have to downgrade with the patch tool to get access to the 1.6.9 binary.
         - The Steam 1.6.14 Windows binary does not have debug symbols but you could attempt to make signatures for it too (that would mean no downgrading for people :smile:)
         - **From MacOS** you can fetch the windows copy using the [steam console](#opening-the-steam-console) `download_depot 212680 212681` (steam will list where the files were saved)
         - **From Linux** you can either use the steam console like MacOS above, or just enable proton and Steam will download the windows EXE. (proton setting will replace your current install, you can also use the console method above if so desired)
      - **Linux Version**
         - From Linux: Install the game, make sure proton/compatibility is not enabled, you should see `FTL.x86` and `FTL.amd64` files, this will be 1.6.13 and is the latest version on Steam and is what Hyperspace is built for on Linux.
         - **From Mac or Windows** you can fetch the linux copy using the [steam console](#opening-the-steam-console) `download_depot 212680 221002` (steam will list where the files were saved)
      - **Mac Version**
         - From Mac: Install the game
         - **From Linux or Windows**: you can fetch the mac copy using the [steam console](#opening-the-steam-console) `download_depot 212680 212682` (steam will list where the files were saved)
   - **GoG**
      - **Windows Version**
         - Download GoG Galaxy
         - Install FTL
         - Select an older version of FTL from GoG Galaxy (Todo: add pictures)
         - For Linux & MacOS you'll have to still use the Windows instructions to get the binary if you want 1.6.9, if you want the latest 1.6.13b (which does have debug symbols also but isn't valid if you're trying to add new hooks for 1.6.9, then you can just download the latest installer from GoG's website)
      - **Linux Version**
         - Download the latest Linux installer from the GoG website, it'll be a shell script for `1.6.12` that you'll need to run
         - **From Windows**: You can probably run this shell script under Windows Subsystem for Linux to get access to the binary it installs
         - **From Mac**: Unknown but you might be able to run this installer from terminal as-is to get access to the binaries.
      - **Mac Version**
         - **From Mac/Windows/Linux**: Download the Offline Installer for 1.6.13, you can open the `.pkg` file directly in Ghidra without installing it.
   - **Humble Bundle**
      - **Windows Version**
         - Not sure, you might need to contact support to get the 1.6.9 installer.
      - **Linux Version**
         - **From Linux/Mac/Windows**: Download the `1.6.12` zip directly, unzip somewhere
      - **Mac Version**
         - **From Linux/Mac/Windows**: Download the `.dmg` directly, I think Ghidra can open this directly (but untested)
   - **Epic/Microsoft/Other Sources**
      No Linux or Mac binaries provided, unknown how to get old Windows binaries other than the downgraders on the forums
3. Copy all the binaries you wish to examine to their own project folder for Ghidra, you don't need to keep them in their original locations
4. Open them in Ghidra, see special instructions for each type:
   - Windows Binaries
      - After importing the EXE but before opening it you must change the language
      - ![image](https://user-images.githubusercontent.com/1423894/172201781-e00e2107-4feb-47d3-bd45-2938811b5fcc.png)
      - For Windows we must set the language to "x86" "default" "32" "little" "gcc"
      - ![image](https://user-images.githubusercontent.com/1423894/172202026-b8fcfc70-447f-4e6d-bad3-68886d5af201.png)
   - Mac Binaries
      - Depending on which file you used (the pkg, dmg, or the direct binary from Steam) your Ghidra might look a little weird, if using the `pkg` file from GoG it'll be buried under a bunch of folders like so:
      - ![image](https://user-images.githubusercontent.com/1423894/172202688-b48e90c9-0ea7-40c3-8428-fbe96772b4e4.png)
      - Steam one will probably be just `FTL` and the `dmg` I don't know yet.
      - The default language setting is "x86 default 64 little gcc" it is unknown if we should try "x86 default 64 little clang" or not at this time to get better decompile results, you could try both and find out which provides more accurate results and update this wiki.
      - ![image](https://user-images.githubusercontent.com/1423894/172203030-b2c70392-6fb0-40dc-bdc9-c84b48186222.png)
   - Linux Binaries
      - There is nothing special for the Linux binaries, they should be already autodetected as gcc (32 or 64 depending on the binary you're looking at)
5. When opening the first time you'll be prompted for auto-analysis, ***STOP and read below***!
   - You must adjust the DWARF debug item count (Mac does not seem to have DWARF information or this option)
   - ***Attention Windows Binaries*** *If you do not see this option on a windows binary (on any host system) you might of not set the language correctly above*
   - On Windows & Linux binaries, adjust the `Debug item count limit` to a higher number, adding a `0` is sufficient or changing the first number to a `3` as it only needs a number slightly higher than the default anyways
   - ![image](https://user-images.githubusercontent.com/1423894/172203859-1c02ee57-d4a6-4c97-b185-61fba29590a3.png)
   - ***Hit APPLY first*** and then Analyze
   - Note: If you have already run the analysis you can get to this window again from the `Analysis` tab
   - ![image](https://user-images.githubusercontent.com/1423894/172204501-3aaec6c0-1e3a-42bd-901e-0d71ccea0bb6.png)
   - Note: Binaries without any debugging information (such as Windows Steam 1.6.14) will not have any DWARF information let alone other debugging information, but a lack of DWARF does not imply a lack of other debugging information like with the Mac binaries.
   - DWARF provides original struct information & function argument names, it will be very helpful in reverse engineering & even finding signatures when comparing functions but it is not 100% required.
6. Let the analysis happen, repeat for any other binaries you wish to also analyze, depending on your hardware this might take a significant amount of time.
7. After the analysis has run, save the opened file in Ghidra, unless you like the pain of running the analyzer every time.

### Opening the Steam Console
#### Windows
`Win`+`R`
Type `steam://open/console`
#### Linux
From the terminal run:
If steam isn't running
```sh
steam -console
```
If steam is already running
```sh
steam steam://open/console
```
#### MacOS
Close steam
From the terminal run:
```sh
/Applications/Steam.app/Contents/MacOS/steam_osx -console
```