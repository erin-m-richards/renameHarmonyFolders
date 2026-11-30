# renameHarmonyFolders
When using 'Write Archive' to export images from the Revvity Opera Phenix and Harmony 5.2/5.3, TIFs export in folders with GUID names rather than with user-given platenames.

<img width="405" height="471" alt="Screenshot 2026-11-24 123419" src="https://github.com/user-attachments/assets/4182d5ba-05ac-4639-9aef-2d2a0645b9e3" />

&emsp;

The user-given platenames for these folders are in an .xml file inside of each folder.

&emsp;&emsp;hs\ → folder named for GUID\ → xml file named for GUID

This package is a Python script to rename each folder from its original GUID name to the user-given platename (to make them more human-readable).

_Note: Renaming the folders does not allow these data to be read back into Harmony using 'Read Archive'. Folders must be renamed to their original GUID name before trying 'Read Archive'._

______________________________________________________________________________

## Inputs:
  - Pop-up window that asks the user to select the 'hs' Archive file that was created using 'Write Archive' to export data from Harmony 5.2/5.3.

## Outputs:
  - .csv file with old folder names (GUIDs) and new folder names (user-given platenames)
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

3. (Run) A pop-up window will appear asking you to select the 'hs' archive folder that contains your exported images.
4. (Run) A .csv output file is generated, matching each folder GUID to the user-given platenames in the .xml file. If desired, make changes to the 'NewPlateName" column of this .csv and save it BEFORE the next step.

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

5. (Run) A pop-up window will appear with a choice between renaming the folders in place (Rename) or renaming copies of the folders (Copy).
6. (Run) Any issues with folders will appear in the Terminal as a printed message. Otherwise, a printed message in the Terminal will tell you that all folders were processed successfully.
7. (Run) A .txt output file is generated with the details of the run (including folder names before and after the run).

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

8. (Run) Close the Terminal by clicking on the Terminal and pressing Enter.
