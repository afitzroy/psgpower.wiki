# Download necessary external software (MATLAB, EEGLAB, ERPLAB).

## MATLAB
Download an appropriate version of MATLAB onto the computer you are using if you do not already have it. MATLAB is available to all UMass faculty, staff, and students for free; if you are associated with UMass you can visit Mathworks' UMass portal page (https://www.mathworks.com/academia/tah-portal/university-of-massachusetts-amherst-40702063.html) and log in with your UMass NetID and password to download the software instantly. Five-college students (and users at other institutions) may also have free access to MATLAB through a campus agreement, and should contact their local IT department for guidance. Non-UMass SomneuroLab members with no means to freely download MATLAB on their own should contact their supervisor or the lab manager for further help.

### For PSGpower_GUI
PSGpower_GUI is a “modern” MATLAB AppDesigner app, and therefore requires MATLAB 2018a or later to run. Because PSGpower_GUI is developed using 2018a, that is the recommended MATLAB version to use. You may be able to use newer versions, as AppDesigner apps are supposed to be forward compatible, but some MATLAB users have reported issues with forward compatibility of other AppDesigner software, so proceed with caution. Additionally, The Mathworks has a tendency to change things in new MATLAB versions in a way that breaks existing code, so if you choose to use a newer version than 2018a you may run into unanticipated issues.

### For PSGpower_classic
PSGpower_classic was developed primarily in MATLAB 2016a, so that is the recommended version to use.

## EEGLAB
Download EEGLAB v13.6.5b from https://sccn.ucsd.edu/eeglab/index.php. Do NOT use any other version of EEGLAB than v13.6.5b, even though there are newer ones available. PSGpower is heavily dependent on EEGLAB, and using any other version than v13.6.5b could introduce issues that result in your EEG data silently (i.e., without warning) being processed differently than how you requested. You have been warned. SNL members: if needed, a .zip file containing EEGLAB v.13.6.5b can be found in /Y:/SNL/Business/Software/.

## ERPLAB
Download ERPLAB v6.1.4 from https://github.com/lucklab/erplab/releases. PSGpower is developed using ERPLAB v6.1.4 and has known issues with ERPLAB v7.0.0, so using other versions is not recommended (though it may be possible if absolutely necessary, as all known issues with ERPLAB v7.0.0 have been accounted for in code).  SNL members: if needed, a .zip file containing ERPLAB v6.1.4 can be found in /Y:/SNL/Business/Software/.

# Install and set up necessary external software and plugins.

## Install MATLAB
Install MATLAB using the downloaded installer program and following the built-in prompts. 

## Install EEGLAB/ERPLAB
Extract the EEGLAB .zip file to an easy-to-find location on the computer (recommended location is /Documents/MATLAB/). Extract the ERPLAB .zip file to the ‘plugins’ subfolder of your EEGLAB directory (e.g., /Documents/MATLAB/eeglab13_6_5b/plugins/).

## Add EEGLAB to the MATLAB path
Open MATLAB. Click the ‘Set Path’ button under the Home toolbar tab. Click the ‘Add Folder…’ button, then navigate to your EEGLAB directory (e.g., /Documents/MATLAB/eeglab13_6_5b/) and click ‘Select Folder’. Click ‘Save’ in the Set Path window to avoid having to take this step every time you launch MATLAB. Type ‘eeglab’ at the MATLAB command prompt (without the quotes), and press enter. If the path was edited correctly, the EEGLAB GUI will open.

## Install necessary EEGLAB plugins 
See https://eeglab.org/others/EEGLAB_Extensions.html for troubleshooting with these steps.

### Import extensions
Open EEGLAB, then choose the ‘File -> Manage EEGLAB extensions -> Data import extensions’ menu option. Check the Install checkbox for the ‘Biosig’ and ‘bva-io’ plugins, then click OK. Wait for plugin installation to complete.

### Data processing extensions
Open EEGLAB, then choose the ‘File -> Manage EEGLAB extensions -> Data processing extensions’ menu option. Check the Install checkbox for the ‘Fieldtrip-lite’ plugin, then click OK. Wait for plugin installation to complete.

**Note: Some PSGpower workflows rely on Fieldtrip functions not included in the Fieldtrip-lite plugin. These functions are distributed with PSGpower (in the /externals/ subdirectory), and no additional steps should be needed to install them. However, if you get error messages referring to missing files starting with “ft_” (e.g., “ft_chantype.m”), and you do not have any standalone versions of Fieldtrip installed on your computer, you could try copying all files starting with “ft_” in the /PSGpower/externals/ directory to another location, then adding that location to your MATLAB path as described above for EEGLAB. If you do have a separate standalone Fieldtrip installed on your MATLAB path and experience PSGpower errors, you may be able to solve the errors by starting a new MATLAB instance, removing all Fieldtrip entries from your MATLAB path, saving the path, and restarting MATLAB.**

# Download the latest version of PSGpower and associated helper programs.

## Install Git
Install a Git client for your operating system. If you have never used Git before, “[Sourcetree](https://www.sourcetreeapp.com/)” is the recommended choice; however, any Git client you are comfortable with will work fine.

## Clone PSGpower
Clone the PSGpower repository from https://bitbucket.org/cognaclab/psgpower.git to an easy-to-find local folder (e.g., /Documents/PSGpower/). Add that folder to your MATLAB path. SNL members: The PSGpower repository is currently private, to avoid accidentally sharing internal details about our experiments with the world. For access, you can log in to BitBucket using the lab account (username and password can be found in the “Cognac User Names/Passwords” document shared on the siestalab@gmail.com Google Drive).