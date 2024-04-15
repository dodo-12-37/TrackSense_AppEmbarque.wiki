# Welcome to your TrackSense Embedded Application!

Here, you will find a description of how the embedded application works.

You will also find the information necessary for using the application.

## Required Hardware

- Your TrackSense Lilygo
- A computer
- Git
- Visual Studio Code
    - PlatformIO
- A USB-C cable

## Installation Procedure

Before getting started, make sure you have connected the components!

1. Download Visual Studio Code [available here](https://code.visualstudio.com/Download)
2. Install the PlatformIO plugin [available here](https://platformio.org/install/ide?install=vscode)
3. Install Git [available here](https://git-scm.com/downloads)
4. Retrieve the application code from GitHub
    - Create a directory `TrackSense` at the root of your hard drive
    - Open a terminal in the `TrackSense` directory
    - Clone the repository using the command `git clone https://github.com/dodo-12-37/TrackSense_AppEmbarque.git`
5. Run Visual Studio Code
6. Open the directory `TrackSense/TrackSense_AppEmbarque\src\AppEmbarqueeTS`
    > ![Open a folder](./Images/VSCode-Ouvrir_dossier.PNG)
7. Wait for PlatformIO to launch automatically.
8. Connect your TrackSense using the USB-C cable.
9. **!! ATTENTION !!** There should be no microSD card in the Lilygo.
10. In Visual Studio Code, go to the PlatformIO extension and then to `PROJECT TASKS/release/Platform`, and click on `Build Filesystem Image`
    > ![Build File System](./Images/VSCode-Build-Filesystem-Image.PNG)
11. Verify that the compilation has succeeded before continuing
    > ![Build File System](./Images/VSCode-Build-Filesystem-Image_Success.PNG)
12. In `PROJECT TASKS/release/General`, click on `Upload Filesystem Image`
    > ![Upload File System](./Images/VSCode-Upload-Filesystem-Image.PNG)
13. Wait until the loading on TrackSense is complete
    > ![Upload File System](./Images/VSCode-Upload-Filesystem-Image_Success.PNG)
14. In `PROJECT TASKS/release/General`, click on `Build`
    > ![Build](./Images/VSCode-Build.PNG)
15. Verify that the compilation has succeeded before continuing
    > ![Success](./Images/VSCode-Build_Success.PNG)
16. In `PROJECT TASKS/release/General`, click on `Upload`
    > ![Upload](./Images/VSCode-Upload.PNG)
17. Wait until the loading on TrackSense is complete
    > ![Success](./Images/VSCode-Upload_Success.PNG)
18. Your TrackSense should start, and the initialization page will appear
    > ![Boot](./Images/TS-Reboot.gif)
19. Disconnect the TrackSense
20. Congratulations! You have installed the embedded application on your TrackSense! You can now proceed to the next step [here](https://github.com/dodo-12-37/TrackSense/wiki/Home_en-US#3-your-cloud)!
