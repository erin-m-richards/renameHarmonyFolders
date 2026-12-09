# renameHarmonyFolders
When using 'Write Archive' to export images from the Revvity Opera Phenix and Harmony 5.2/5.3, TIFs export in folders with GUID names rather than with user-given plate names.

<img width="740" height="790" alt="renameHarmonyFolders_input" src="https://github.com/user-attachments/assets/6f9032d4-fe3b-4236-810c-af200fb8747c" />

&emsp;

The user-given plate names for these folders are in an .xml file inside of each folder.

&emsp;&emsp;hs\ → folder named for GUID\ → xml file named for GUID

This package is a Python script to rename each folder from its original GUID name to the user-given plate name (to make them more human-readable).

_Note: Renaming the folders does not allow these data to be read back into Harmony using 'Read Archive'. Folders must be renamed to their original GUID name before trying 'Read Archive'._

&emsp;&emsp; Restoration of the original GUID folder names can be done using another Python script [restoreHarmonyFolders](https://github.com/erin-m-richards/restoreHarmonyFolders/).

<img width="640" height="270" alt="renameHarmonyFolders_output" src="https://github.com/user-attachments/assets/2c842326-5823-4f7d-bbdf-e64f759beb11" />

______________________________________________________________________________

## Inputs:
  - Pop-up window that asks the user to select the 'hs' Archive folder that was created using 'Write Archive' to export data from Harmony 5.2/5.3.

## Outputs:
  - .csv file with old folder names (GUIDs) and new folder names (user-given plate names)
  - Directly renamed folders _or_ renamed copies of the folders, depending on user input

______________________________________________________________________________

## Required packages (may work with lower, but has not been tested)
  - python 3.13 and dependencies
  - pip 26.2 and dependencies
  - pandas 3.1 and dependencies
  - lxml 6.1 and dependencies

All packages are contained in the env.yml file.

______________________________________________________________________________

## Installation and Running instructions (.exe application)
1. (Install) Download fixHarmonyFolders.exe or install the latest "App_" Release to your computer.
2. (Run) Double-click the fixHarmonyFolders.exe application. A Terminal will open.

&emsp;&emsp;&emsp; Note: It may take up to 20 seconds between the Terminal opening and the application running.

3. (Run) A pop-up window will appear asking you to select the 'hs' Archive folder that contains your exported images.
4. (Run) A .csv output file is generated, matching each folder GUID to the user-given plate names in the .xml file. If desired, make changes to the 'NewPlateName" column of this .csv and save it BEFORE the next step.

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

5. (Run) A pop-up window will appear with a choice between renaming the folders in place (Rename) or renaming copies of the folders (Copy).
6. (Run) Any issues with folders will appear in the Terminal as a printed message. Otherwise, a printed message in the Terminal will tell you that all folders were processed successfully.
7. (Run) A .txt output file is generated with the details of the run (including folder names before and after the run).

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

8. (Run) Close the Terminal by clicking on the Terminal and pressing Enter.

______________________________________________________________________________

## Installation instructions (conda environment and python script)
1. (Install) Download env.yml and renameHarmonyFolders.py or install the latest "Script_" Release to your computer.
2. (Install) In Terminal, create necessary conda environment with ``conda env create -f full\path\to\env.yml``.
3. (Run) Activate conda environment with ``conda activate renameHarmonyFolders``.
4. (Run) Run python script with ``python full\path\to\renameHarmonyFolders.py``.
5. (Run) A pop-up window will appear asking you to select the 'hs' Archive folder that contains your exported images.

&emsp;&emsp;&emsp; Note: It may take up to 20 seconds between the Terminal opening and the application running.

6. (Run) A .csv output file is generated, matching each folder GUID to the user-given plate names in the .xml file. If desired, make changes to the 'NewPlateName" column of this .csv and save it BEFORE the next step.

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

7. (Run) A pop-up window will ask you to select the .csv output file. If you press 'Cancel' or close the window, the program will continue with the unedited version of the .csv file.
8. (Run) A new pop-up window will ask if you'd like to rename the folders directly (Rename) or if you'd like to rename copies of those folders (Copy).
9. (Run) Any issues with folders will appear in the Terminal as a printed message. Otherwise, a printed message in the Terminal will tell you that all folders were processed successfully.
10. (Run) A .txt output file is generated with the details of the run (including folder names before and after the run).

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

11. (Run) Close the Terminal by clicking on the Terminal and pressing Enter.

&emsp;

_After you run Steps 1-3 above_, you can also turn this script into its own .exe application on your own computer with:
1. Download the [PyInstaller](https://pyinstaller.org/en/stable/) package with ``pip install PyInstaller``.
2. Then run ``pyinstaller --clean --onefile --name renameHarmonyFolders path\to\renameHarmonyFolders.py``. It may take a while to compile.
3. After it is complete, you can simply double-click the renameHarmonyFolders.exe file to run the program.

______________________________________________________________________________

## Troubleshooting
Interpreting ``sys.exit`` codes:
&emsp;&emsp;&emsp; 0: Code ran successfully.
&emsp;&emsp;&emsp; 1: Error caused by not choosing an 'hs' Archive folder.
&emsp;&emsp;&emsp; 2: Error caused by not choosing either 'Rename' or 'Copy'.
&emsp;&emsp;&emsp; 3: Error caused by choosing a .csv file where the whole NewPlateName column is ``None``. No files will be renamed.