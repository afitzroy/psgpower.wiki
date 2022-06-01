# Preparing your data

To use PSGpower, all of your EEG and stage notation data **must be stored in the same folder**, and all files for a single participant **must have exactly the same file name except for the extension** (e.g., {PSG101-2.vmrk, PSG101-2.vhdr, PSG101-2.eeg, PSG101-2.mat} for a single BrainVision participant scored in Hume). 

_SNL users: The recommended approach is to create a folder on the IALS server [i.e., /SNL/{YourExperiment}/Data], and to copy/move the raw EEG and stage notation files for each subject into that folder._

If the EEG file and stage notation file for a participant do not have **exactly** the same file name other than the extension, PSGpower will not be able to process that participant’s data. So, if participant PSG101’s EEG file is named PSG101-2.eeg, but their stage notation file is named PSG101-2_ABF.mat, PSGpower will exit with an error when attempting to process PSG101. This is the source of the majority of PSGpower errors, so if you are having issues processing your data this is the first thing (and the second, and the third…) you should check. 

PSGpower can process EEG recordings from a number of systems (CometPlus, Aura, MRplus, LiveAmp, Embletta), and you can notate sleep stages using a selection of software packages (TWin, Hume/SleepSMG, RemLogic). **PLEASE NOTE** that whichever recording system and staging software you use, you must run PSGpower on the **raw** (i.e., NOT preprocessed for staging or anything else) version of your EEG data. Any other approach will lead to unpredictably incorrect outcomes. The rest of this section details how to export raw EEG and stage notation data (sufficient for input into PSGpower) from the different acquisition systems supported in the initial PSGpower release.

# If TWin (![image](https://user-images.githubusercontent.com/6626048/171051035-a0555845-bc1d-47f0-879a-d4a20a96aa76.png)) was used:

## Prepare a clean, referential version of each PSG file for exporting
### Open the recording in TWin
### Make the recording “referential” (i.e., remove any recording montages, show the data as they came into the amplifier [referenced only to the REF electrode])
1.	Open the Review Properties dialog
2.	Choose the Select Montage tab
3.	Click the Make Referential button
### Remove all filters, use as wide of a bandpass as possible for the recorded data
1.	Open the Review Properties dialog
2.	Choose the Waveform Settings tab
3.	Set the Low(pass) and High(pass) filters to ‘None’ using the dropdown menus
4.	Make sure the Notch filter box is Unchecked
### Make sure Sensitivity is set to 100 μVp-p
1.	Open the Review Properties dialog
2.	Choose the Waveform Settings tab
3.	Make sure Sensitivity is being measured in ‘uVp-p’ units, and that the Sensitivity is set to 100.
## Export the PSG data to an .edf file
### Choose the File menu option ‘Export TWin data’
### Check the box to ‘Include disconnect time’.
If you do not do this, your stage notation information will not line up correctly with your EEG in PSGpower. For example, if you started the PSG recording in the lab then disconnected the participant for an at-home recording, your notation file will represent that time passed while the participant was disconnected; the EDF file will not, unless “disconnect time” (i.e., flat waves for the duration of the disconnection/pause) is included.
### Click the export to EDF button
Save using the naming convention ‘PID_group.edf’, where PID is your participant ID code (e.g., PSG101) and group is any relevant group label (e.g., ‘nap’ or ‘adhd’). If your group/PID relationships should be kept blind, a separate .csv file linking the PIDs to the groups can be created. 

**NOTE: The file extension must be lowercase (‘.edf’), not uppercase (‘.EDF’). If you use anything other than lowercase ‘.edf’ PSGpower will not correctly save output files.**
## Export sleep stage notation data
With the recording open in TWin, click the ‘Open notation file’ button (icon looks like an open folder) and load the .tfn notation file with your sleep staging information

Click the Notation List button (icon looks like a felt tipped pen with a capital N). With the Notation List open, choose the File menu option ‘Export TWin data’. Click the Export to Microsoft Word button. The notation data will pop up in a Word window, assuming you have Word installed.

Save the notation file in Word as a .txt document, using the naming convention ‘PID_Notations.txt’. Note that you MUST select ‘Plain text’ from the ‘Save as type’ drop-down menu, just typing .txt at the end of the file name is not enough. 

Note that mistakes in this process are easy to make, but can be costly in terms of time! If you do make a mistake in exporting, you will need to re-export all of the notation files again- so take your time check the first output notation file if need be to ensure you’ve got it right.

**NOTE: TWin’s Export to Microsoft Word function relies on an Office macro that is only compatible with Office 2007 and earlier.** _(SNL users: If needed, the installer files for Office 2007 Professional can be found in /Y:/SNL/Business/Software/OfficePro2007. Alternatively, a VirtualBox format Virtual Machine (VM) has been created with TWin 4.5.3 and Office 2007 Professional installed on a 64-bit Windows 7 OS. This VM can be found at /Y:/SNL/Win7-64_TWin, and may be a more convenient way to get the esoteric software stack needed to export TWin notation files [especially if your computer is not running Windows].)_

**NOTE: PSGpower removes lines from the notation file prior to the first line containing one of {'Stage - W', 'Stage - R', 'Stage - N1', 'Stage - N2', 'Stage - N3', 'Stage - N4'}. Prior to 2018-09-12 it removed all lines prior to the first 'Stage - W'.**

# If BrainVision (![image](https://user-images.githubusercontent.com/6626048/171051118-178200eb-a28e-4b81-8e53-757758c98a89.png)) was used:   

## Export EEG data
No export to .edf is necessary for BrainVision data as long as the raw data are saved in [.vhdr, .vmrk, .eeg] format.

If your data are not in that format, try to export them to that format using BV Analyzer. If you cannot, exporting to .edf may work but running PSGpower on this output is not guaranteed to be compatible, and could appear to work fine while actually introducing issues into your data.

**REMINDER: You should always be loading your RAW data files into PSGpower. That is, the full bandwidth [.vhdr, .vmrk, .eeg] files exactly as they were recorded. Do NOT run PSGpower on copies of the data that have been processed for other reasons (e.g., filtered and submontaged for sleep scoring), unless you are absolutely sure you want to do that and you fully understand the ramifications.**

## Save sleep stage notation info in SleepSMG format 
**NOTE: Hume seems to work well too, but be cautious and make sure to sanity check your data. If you run into odd issues using Hume-scored data please contact ahren.fitzroy@gmail.com to debug.**

Make sure the .mat file containing stageData from SleepSMG/Hume is named the same as your .vhdr file and stored in the same folder. That means, if your .vhdr file is named “PSG101-2_Nap_v2_part6.vhdr” and it is stored in C:/science/experiment_name/PSG/, then your staging file needs to be named “PSG101-2_Nap_v2_part6.mat” and be stored in the same folder. If there is even the slightest difference between your EEG file name and the staging file name, PSGpower will fail when trying to run that subject. This is the most common source of PSGpower errors, so be careful!

ALTERNATE APPROACH: If desired, you may be able to perform sleep scoring of BrainVision data using RemLogic. If you are able to get your BrainVision-format data imported correctly into RemLogic, you can stage your data there then export your stage notation files for use in PSGpower following the guidance in the next section.
 
# If RemLogic (![image](https://user-images.githubusercontent.com/6626048/171051155-329a283c-1185-4028-9f2f-8b319b7217d9.png)) (e.g., Embletta) was used:

Please note that RemLogic EEG data and stage notation support is functional, but remains a work in progress. Take care to sanity check your results when working with RemLogic format data, and contact ahren.fitzroy@gmail.com if you find issues with this implementation. Thank you!
 
## Export the .ebm format PSG data to an .edf file
Open your raw data file in RemLogic. Choose the menu option ‘File -> Export -> Generic data’ (I believe this is what it is called- the first option in the Export submenu is what you should use).

When the Export Data Wizard appears, browse through the selected electrodes to export and make sure that only the unfiltered channels are selected for exporting. That is, ensure that any channel that lists filter settings (HC = xx, LC = xx) in the shown column is unselected (greyed out), and that all channels without applied filters are selected (shown in black).

Choose to export the data using the European Data Format (EDF), then choose where to save your .edf file on the hard drive (make sure you remember where you save to). **Do not apply gain adjustment.**

The “Ready To Export” page should look exactly like this, with the exceptions that the number of channels will likely differ and the file destination will differ. If it does, click ‘Next’ and save. 

![image](https://user-images.githubusercontent.com/6626048/171051444-17d688c0-d4bd-4395-91c4-e76f1447b9da.png)

## Export your sleep stage notations to a .txt format readable by PSGpower.
Choose the menu option ‘File -> Export -> Events’ to open the Event Export dialog.
### In the ‘Events’ tab of the Event Export dialog:
1.	Choose the ‘Sleep Scoring’ Event Palette from the drop down menu. 
2.	Choose to export events by Type.
3.	Select all event types in the Events: field on the left, then click the ‘Add >’ button to move them all to the Analyze: field on the right.
### In the ‘Options’ tab of the Event Export dialog:
1.	De-select the ‘Use Patients folder for output Files’ checkbox. Choose an appropriate path to save your output stage notation .txt files.
2.	Save using the ‘Text Format’ file format.
3.	Set your options checkboxes to look like this figure

![image](https://user-images.githubusercontent.com/6626048/171052815-a1b9d3f3-6905-47ed-95ff-61c0d8c76ea4.png)

### In the ‘Event Filter’ tab of the Event Export dialog:
1.	If necessary, de-select the Sleep Stage Filter and Position Filter options. You do not want to filter your notation data.
### Click ‘OK’ to export your stage notations
