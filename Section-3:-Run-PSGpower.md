# Launch PSGpower

Always start your work session by ensuring you have the most up-to-date version of PSGpower. PSGpower is in active development, so using the most up-to-date version will ensure you have the most recent bug fixes and features. 

When PSGpower is up-to-date, open MATLAB and navigate to your local PSGpower folder using either the Current Folder pane or the Address bar (red arrows in Fig 1). To launch PSGpower, you can either right-click “PSGpower_GUI.mlapp” in the Current Folder pane (highlighted in grey in Fig 1) and choose Run from the pop-up context menu, or type PSGpower_GUI at the command prompt (the >> prompt in the Command Window pane) and hit Enter.

**Add PSGpower to the MATLAB path (optional):** Click the ‘Set Path’ button under the Home toolbar tab in MATLAB. Click the ‘Add Folder…’ button, then navigate to your PSGpower directory and click ‘Select Folder’. Click ‘Save’ in the Set Path window to avoid having to take this step every time you launch MATLAB. Type PSGpower_GUI at the MATLAB command prompt, and press enter. If the path was edited correctly, PSGpower will open.

![image](https://user-images.githubusercontent.com/6626048/171438426-e97437ae-e1ca-49ff-a30c-2ba370cb23dd.png)

Figure 1 - MATLAB prior to launching PSGpower

# Step 1: Select your experiment and files

The PSGpower GUI is broken into four broad panels, representing four “Steps” in the analysis process. When you first launch PSGpower, only Step 1 (the top left panel) is visible. Use the Step 1 panel to tell PSGpower what experiment you are working on, and/or where your files are stored. 

If you have previously saved PSGpower run settings using the ‘Export PSGpower Parameters’ button, you can import them now (or at any later time) using the ‘Import PSGpower Parameters’ button. Parameters are also exported automatically as “::YourDataDirectory::/EEG_GroupOutput/logs/PSGpower Parameter Export_lastrun.mat” each time PSGpower is run (i.e., ‘Analyze’ is clicked), so even if you did not manually export them, you can import your last run settings to save time.

![image](https://user-images.githubusercontent.com/6626048/171054025-a902f3ca-450e-44d4-aa7e-7013e68bc114.png)

Figure 2 - PSGpower when first launched

## Experiment name
The "Experiment name:" drop-down list is intended only for users in the Somneuro Laboratory. All other users should choose the “Custom” entry in this list. The "Custom" entry allows you to create a custom preprocessing text file (loaded in Step 4) if there are channel operations or other manipulations you want to perform on your data. For example, adding in a flat channel to represent the recording reference electrode. The custom preprocessing text file is imported as raw MATLAB code and evaluated by PSGpower at runtime, so it can contain any data manipulation you want to perform.

Because PSGpower stores data internally in EEGLAB format, see the [EEGLAB Scripting Tutorial](https://eeglab.org/tutorials/11_Scripting/) for inspiration/guidance on how to write appropriate custom preprocessing code. However, it is recommended to keep custom preprocessing to only channel metadata operations like relabeling and reorganization, as rereferencing, filtering, artifact marking, and other signal preprocessing is performed automatically by PSGpower later. 

_SNL users: Many experiments conducted prior to Spring 2020 (i.e., pre-COVID) have settings for preprocessing and other experimental details hardcoded into PSGpower. If you are analyzing data from one of these experiments you should choose it from the “Experiment name:” drop-down list (red arrow in Fig 2). This will use Ahren’s code for preprocessing and experiment-/equipment-specific settings. Note that Ahren’s preprocessing code is transparent and readable in the /Settings Files/SomNeuroLab2020_Preproc_Settings.txt file distributed with PSGpower, if you want to review existing experiment-specific processing steps._

_For examples of channel operations you might want to perform, see SomNeuroLab2020_Preproc_Settings.txt. The SomNeuroLab2020_Preproc_Settings.txt is formatted as a “switch/case” loop, with a “case” for each experiment. For examples of preprocessing settings appropriate for EEG/PSG data recorded using the various recording systems employed in SNL over time, find and consult the case(s) indicated in the following table in SomNeuroLab2020_Preproc_Settings.txt. Note that experiments [Cuing, Emo_Storybook, SRTOT, EmoPreschool] contain data recorded using multiple recording system types; consulting their cases in SomNeuroLab2020_Preproc_Settings.txt demonstrates how to accommodate this type of dataset in PSGpower._

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">


<body lang=EN-US style='tab-interval:.5in'>
<!--StartFragment-->

Recording system | Experiment examples
-- | --
Older single-channel   data (Grass Aura PSG) | MEQ_Spindles,   Recon, Cuing, EmoPreschool
Older cap   data (Grass AS40+) | ADHD_SE_ABF,   EmoPhys, Cuing, EmoPreschool
Newer   single-channel data (Natus Embletta) | Maryland, Emo_Storybook,   SRTOT
Newer   low-density cap data (BrainVision Liveamp) | Storybook, Emo_Storybook,   Mirror, ITNS, SRTOT
Newer   high-density cap data (BrainVision MRplus) | MRI-SRT,   EMO-MRI

<!--EndFragment-->
</body>

</html>

## Add directory for analysis
Click the “Add directory for analysis” button to open a folder selection window. In this window, navigate to the single directory containing all your EEG/PSG files (in [.edf] or [.vhdr/.vmrk/.eeg] format) and all your sleep staging notation files (in [.txt] or [.mat] format). Remember, these files must all be stored in a single directory (no subdirectories), and the EEG/PSG and staging notation file for a single participant must have EXACTLY the same name other than the file extension (see Figs X and Y). When you have navigated to the correct folder, click “Select Folder”.

**Note: Ahren previously hardcoded the ability to read EEG/PSG and staging notation data from participant-specific subdirectories for a handful of studies (MRI-SRT, EMO-MRI, Storybook?). However, this approach is heavily specific on how the subdirectories are organized, so in the interest of broad compatibility PSGpower only officially supports the single directory (no subdirectories) data storage approach for new experiments (i.e., those using the “Custom” option). However, this option is clear in the PSGpower source code for the indicated studies, so if interested a future developer could expand this approach to be experiment-agnostic. Anyone interested in contributing to PSGpower development (now or in the future) should email ahren.fitzroy@gmail.com.**

![image](https://user-images.githubusercontent.com/6626048/171055240-dc41e18b-6a98-487b-b3e4-dd0c705513f3.png)
Figure 0.3 - This will crash PSGpower, why? Highlight this block for the answer: [the staging .mat files all 
include ‘_KGR’ in the filename, whereas the EEG files do not.]

![image](https://user-images.githubusercontent.com/6626048/171055305-734d2575-4ab6-47f4-a124-c546f4c1d6fa.png)
Figure 0.4 - This won't crash PSGpower, why? Highlight this block for the answer: [the staging .mat files have the same filenames as the EEG files, other than the file extensions, for all participants.]

**Note 2: If the recordings in your dataset do not all share the same parameters, e.g. some datasets were collected using an Embletta system whereas others were collected with a LiveAmp system, PSGpower has experimental support for processing these data files in a single batch. To try this, you need to create a comma separated value (.csv) file in your data directory called “PID_Condition_Montage_Key.csv” that defines the mapping of recordings to parameter types. The information in this file has to follow a specific format; for an example (from the Emo_Storybook project), see the “PID_Condition_Montage_Key_Example.csv” file distributed with PSGpower in the /documentation/ subdirectory. Whichever labels (e.g., “CHILD_LIVEAMP”, “EMBLETTA”) you apply to your recordings in the Montage_Key.csv file, you can then refer to in your Preproc_Settings.txt file to engage in the appropriate preprocessing steps for each recording; see the Emo_Storybook section of SomNeuroLab2020_Preproc_Settings.txt for an example. The alternate approach is to run separate subbatches of your data comprised of only one set of recording parameters at a time (e.g., run a batch of all Embletta recordings, and another batch of all LiveAmp recordings).**

## Sleep stage notation software
After selecting your data directory, a new drop-down list will appear in the Step 1 panel allowing you to select which software you used for sleep stage notation. The options are SleepSMG/Hume, TWin, or RemLogic.

<EDIT NEEDED: Add something about the method for dealing with different staging types across datasets, unless that option is completely unavailable- in which case emphasize that>

<EDIT NEEDED: Add something about the experimental ‘None’ option, e.g., what does it do, what are the risks?>

## EEG Sampling Frequency
Input the sampling rate of your EEG/PSG recordings when asked. If you are unsure of this, consult your project supervisor. If needed, you can enter a wrong value here and PSGpower will detect that it is wrong, determine and report the correct sampling rate from the data, and exit so you can try again. 

After you have entered your sampling frequency, hit enter to proceed. This will cause the file list to appear in Step 1 (red arrow in figure X), and also reveal the Step 2 panel. 

![image](https://user-images.githubusercontent.com/6626048/171055395-e9b571fd-d713-4c49-9e5d-d8a564dad263.png)

## Choose subset (optional)
After you have selected a data directory, the file list will show the EEG/PSG file filename for each participant that was detected in that directory. In some cases you may not want to process all the data files that were detected, such as if a particular participant had a false start recording (e.g., SRTOT_03.vhdr), before their real session recording (e.g., SRTOT_03_02.vhdr). In this case, you can click the “Choose Subset” button to select only whatever subset of the detected data that you DO want to process. 

After clicking “Choose Subset”, use the Ctrl and/or Shift keys to select whichever files you DO want to process in the file list, then click the “Update File List” button to confirm your choice (see Figures ? and ?). You can repeat this process as many times as desired. If you need to re-add data files after subsetting, you can start Step 1 over by clicking the “Add Directory for Analysis” button again. 

![image](https://user-images.githubusercontent.com/6626048/171055441-2db3a5f9-70fa-4ad3-a6df-35530b44bbf7.png)

Figure 0.5 - Selecting a subset

![image](https://user-images.githubusercontent.com/6626048/171055465-764eb6f6-e3df-4ca3-926f-d22c58398b3b.png)

Figure 0.6 - After subset selection

# Step 2: Select signal processing approach
After providing basic details about your experiment and where to find your data in Step 1, the Step 2 panel will appear (Fig X). The Step 2 panel allows you to choose one of the several analysis modules programmed in PSGpower using the Analysis Method dropdown list (Fig X, red arrow), and then set all of the parameters for that module in the Method tab that appears. The details of each Method, including the locations where output files are saved, are described below. 
 
![image](https://user-images.githubusercontent.com/6626048/171055490-dc794507-1e39-4867-ae2d-f13a46b34347.png)

When you choose a Method from the drop-down list, it causes the Method-specific Parameters tab to appear, along with the Step 3 (Initial frequency band) and Step 4 (Optional settings) panels. When you change your Method selection in Step 2, it updates default settings in Steps 2 and 3.

NOTE: Sometimes this automatic GUI updating can cause error states in the GUI. If you have been clicking around different Method options a lot in one analysis session and PSGpower is running into errors, try restarting the GUI before running your next Method. If you notice a nonsensical result in the GUI at any time please let Ahren know ([ahren.fitzroy@gmail.com](mailto:ahren.fitzroy@gmail.com)), as he is correcting these issues as they are found.

![image](https://user-images.githubusercontent.com/6626048/171055525-8e65f500-8d85-40ce-a050-a655c3ec9bf9.png)
Figure 0.7 - Fully populated PSGpower window

## Hypnogram
 The Hypnogram module generates a basic hypnogram for each participant, briefly displays it on the screen, and saves it to disk as a .png image. You can choose whether or not to also include a (fully redundant) raster plot of sleep stages above the hypnogram. The raster stage plot is a linear hypnogram where each stage is shown as a block of color (Wake/Other = white; NREM1 = cyan; NREM2 = grey; NREM3 = blue; REM = green).

Output: The Hypnogram module saves each participant’s hypnogram as a separate .png file in ::YourDataDirectory::/EEG_GroupOutput/figs/Hypnogram.

![image](https://user-images.githubusercontent.com/6626048/171055560-683798b6-abc7-4e7e-a638-51384b90f3e2.png)
Figure 0.8 - Hypnogram method parameters tab

**NOTE: The Hypnogram module is a great place to start if you have any concerns regarding whether your sleep stage notation files were imported and processed correctly. The hypnogram created by this module reflects PSGpower’s internal representation of sleep staging and how it relates to EEG/PSG recording time, so if the output of the Hypnogram module matches what you see in your original scoring software you can feel confident that sleep staging information was imported and processed correctly. **

Conversely, if output from the Hypnogram module looks off or wrong in any way, or the time axis does not make sense or align with your scoring software, then something has gone wrong with your staging notation import and processing. If so, it is necessary to fix this issue before moving forward, as all processing methods rely on PSGpower’s internal representation of how sleep staging notation aligns with EEG/PSG recording time.

![image](https://user-images.githubusercontent.com/6626048/171055579-f19a8212-00a1-484b-b54a-f4eb906a7457.png)

Figure 0.9 - Hypnogram module output example, including raster stage plot.

## Spectra (EEGLAB)
PSGpower contains two different modules for visualizing the spectral amplitude of your recordings. The first of these modules is Spectra (EEGLAB), a simple frontend for EEGLAB’s [pop_spectopo](https://eeglab.org/tutorials/08_Plot_data/Plotting_Channel_Spectra_and_Maps.html) tool that creates a frequency-domain spectrum from time-domain EEG data. The advantages of using PSGpower for this (as opposed to just opening EEGLAB directly) are: (1) the Spectra modules in PSGpower respect your sleep stage choices indicated in Step 3, so you can easily calculate a spectrum for e.g. stages N2 and N3 only, and (2) PSGpower makes automated batch processing easier.

![image](https://user-images.githubusercontent.com/6626048/171055628-f54de468-bc81-4103-a0e1-00caed59338b.png)

The “time interval for spectra” option allows you to choose a custom time range within your recording over which to calculate the spectrum, enabling you to do things like look at spectral amplitude only from the first two hours of the night, or the last hour. Importantly, time interval selection interacts with sleep stage selection in Step 3. This allows for simple, flexible calculation of frequency spectra for complex portions of the recording like “the first 60 minutes of N2 or N3 sleep”, or “the second 30 minutes of REM sleep”. Additionally, you can specify the x-axis (frequency) limits for the output plot, and you can opt to apply a 60 Hz notch filter (Parks-McClellan) to the recordings prior to generating the frequency spectra.

### Averaging across channels
Shortly after you start the Spectra (EEGLAB) module, a dialog will appear asking you which channels you want to calculate an average spectrum over. Choose the channels you want using this dialog, and continue. You only have to choose for the first participant, then that choice will be used for all participants. 

**Note: Spectra (EEGLAB) will average over the channel indices (e.g., [1, 3, 5, 6]) you choose here for all participants, which is not necessarily the same as channel names (e.g., [Fz, FC2, P6, P8]). So, if channel orders are not identical for all your participants (i.e., different recording montages or systems were used for different participants), you may accidentally average over different electrode combinations for different participants with this tool. In case it is not clear, this would be a catastrophic error that invalidates all downstream analyses, so be careful! Spectra (EEGLAB) has internal logic to check for and avoid this possibility, but it is not foolproof. It is therefore recommended to run participants that have different channel orders (or that were collected using different recording systems) as separate subgroup batches.**

### Averaging across participants
After all participants have been processed, a dialog will appear asking which participants to (grand) average over. If you would like a grand average spectrum plot, choose the desired participants here. Otherwise, choose “none”.

### Output
The Spectra (EEGLAB) module saves the spectra it generates for each participant (i.e., the actual numeric data) as *.mat files in ::YourDataDirectory::/Output/Spectra, and saves images of the spectra as *.png files (per-participant all channels, per-participant channel-averaged, and group-averaged) in ::YourDataDirectory::/EEG_GroupOutput/figs/Spectra. 

**Note: The output from EEGLAB’s ‘spectopo’ function (and therefore, from the Spectra (EEGLAB) module) is presented as log-transformed power spectral density, in units 10*log10(uV2/Hz). These units can also be considered decibels (dB). Power spectral density normalizes spectral power values by the frequency resolution of the spectrum, which is important for comparing across different datasets and analysis methods; for more discussion of the distinction between spectral power and power spectral density, see https://community.sw.siemens.com/s/article/what-is-a-power-spectral-density-psd.** 

![image](https://user-images.githubusercontent.com/6626048/171055660-7f2369d1-13be-4902-83da-4d654522cabf.png)
Figure 0.10 – All-channel spectrum for the first 30 min of N2/N3 sleep from one participant, with scalp amplitude maps every 2 Hz. Note the shift in spindle topography from frontal at 11 Hz (“slow spindles”) to central at 13 Hz (“fast spindles”). The messy topography in the delta band suggests artifacts in this frequency range, which is not uncommon.

![image](https://user-images.githubusercontent.com/6626048/171055673-3f99d8dd-2770-42e6-9230-6d79dfd7bc9c.png)
Figure 0.11 – Channel-aggregated spectrum for the same participant and sleep bout segment, showing the across-selected-channel mean (red), median (blue), and standard deviation (black). The list of channels aggregated across is shown in the figure title. Note the high delta power, and the sigma “bump”. Note also that the mean and median do not diverge substantially, suggesting that there are no outlier channels among those chosen for averaging. A large divergence between mean and median, especially if it is across all/most frequencies, would suggest one or more bad channels made it into the average.

## Spectra (FieldTrip):
The second PSGpower module for visualizing the spectral content of your data is Spectra (FieldTrip), a frontend for FieldTrip’s [ft_freqanalysis](https://www.fieldtriptoolbox.org/reference/ft_freqanalysis/) function. Spectra (FieldTrip) creates a spectrum using an overlapping-windowed FFT approach similar to [Welch’s method](https://en.wikipedia.org/wiki/Welch%27s_method), employing a single Hanning taper. For more info on how ft_freqanalysis works, see the tutorial at http://www.fieldtriptoolbox.org/workshop/madrid2019/tutorial_freq/.

The Spectra (FieldTrip) module also allows the statistical comparison of spectra from two groups using cluster-based permutation analyses (CBPA), as implemented in FieldTrip’s [ft_freqstatistics](https://www.fieldtriptoolbox.org/tutorial/cluster_permutation_freq/) function. For an overview of CBPA in FieldTrip, see the tutorial at https://www.fieldtriptoolbox.org/tutorial/cluster_permutation_freq/. For a published example of the CBPA output from the Spectra (FieldTrip) module, see the Supporting Information of ([Fitzroy, Kainec, & Spencer, 2021; Eur. J. Neuro](https://doi.org/10.1111/ejn.15468)).

Similar to the Spectra (EEGLAB) module, an advantage of using PSGpower (as opposed to FieldTrip directly) is that it respects your sleep stage choices from Step 3, making it easier to see spectral amplitude within only certain sleep stages. Additionally, because Fieldtrip is a command-line driven interface, the GUI of PSGpower makes the ft_freqanalysis and ft_freqstatistics tools more accessible.

![image](https://user-images.githubusercontent.com/6626048/171055706-e563a234-dbca-4cfd-8faa-ab03532af2d5.png)

Similar to the Spectra (EEGLAB) module, for the Spectra (FieldTrip) module you can choose: a custom time range that respects sleep stage choices from Step 3 (allowing e.g. the first 30 min of combined N2/N3 sleep) to use when calculating the spectrum, the x-axis (frequency) limits for the plot, and whether or not to apply a 60 Hz notch filter before calculating the spectrum. Additionally, you can specify the width of the window to use, and the proportion that consecutive windows should overlap by. A good rule of thumb for windowed FFT methods is that your time window should allow at least three full cycles at the lowest frequency of interest; the default window length of 10 sec meets this criterion down to 0.3 Hz, ensuring that spectral amplitude in the lower end of the delta range is properly calculated. If you are interested in looking further down in the subdelta range, a wider window may be advisable.

### Averaging across channels
Shortly after you start the Spectra (FieldTrip) module, a dialog will appear asking you which channels you want to calculate an average spectrum over. Choose the channels you want using this dialog, and continue. You only have to choose for the first participant, then that choice will be used for all participants. 

**Note: Spectra (FieldTrip) will average over the channel indices (e.g., [1, 3, 5, 6]) you choose here for all participants, which are not necessarily the same as channel names (e.g., [Fz, FC2, P6, P8]). So, if channel orders are not identical for all your participants (i.e., different recording montages or systems were used for different participants), you may accidentally average over different electrode combinations for different participants with this tool. In case it is not clear, this would be a catastrophic error that invalidates all downstream analyses, so be careful. Spectra (FieldTrip) has internal logic to check for and avoid this possibility, but it is not foolproof. It is therefore recommended to run participants that have different channel orders (or that were collected using different recording systems) as separate subgroup batches.**

### Averaging across participants 
 - After the initial individual participant spectra are calculated and saved, you get asked to choose the subjects you want to group average over.

 - You can do as many subgroup/group averages as you want; to finish the group average creation, choose ‘none’ in the subject selection dialog

### Comparing participant groups
 - After stopping group average creation, you are given the option to run cluster-based permutation testing (in the frequency domain) between the last two groups you created

### Output
Spectra (FieldTrip) saves the spectra it generates (the actual numeric data) as *.mat files in ::YourDataDirectory::/Output/FTspectra, and saves images of the spectra as *.png files in ::YourDataDirectory::/EEG_GroupOutput/figs/FTspectra. 

(ALSO IT GENERATES FTSTATS in the /EEG_GroupOutput/figs/FTspectra DIRECTORY. NEED TO REMEMBER WHAT IS SAVED IN FTSTATS- IT GETS SAVED BEFORE ANY CBPA IS RUN) 

<ALSO IT GENERATES AND SAVES MULTIPLE SUBGROUP-BASED FIGURES. FOR EACH SUBGROUP, YOU GET: 1/2) A PLOT THAT AGGREGATES AND DISPLAYS SEPARATELY THE ACROSS-CHANNEL AVERAGED SPECTRUM FOR EACH SUBGROUP MEMBER, ONCE WITH ABSOLUTE POWER AND ONCE WITH LOG PSD, and 3/4) A PLOT THAT AGGREGATES AND DISPLAYS THE GRAND (i.e., ACROSS-SUBJECT) AVERAGED SPECTRUMS FOR EACH SUBGROUP THAT HAS BEEN PROCESSED SO FAR. NOTE THAT 3/4 BECOMES DUPLICATIVE IF MORE THAN ONE SUBGROUP IS PROCESSED; I SHOULD CHANGE THE CODE TO ONLY RUN THAT PART FOR THE LAST SUBGROUP. THESE FIGS ARE ALL SAVED IN THE EEG_GROUPOUTPUT LOCATION.>

<ALSO IT DOES NOT LOOK LIKE ANY OUTPUT WAS SAVED FROM CBPA PERFORMED ON THE DOCDEMO DATA, IN WHICH NO CLUSTERS WERE FOUND. A PLOT OF TEST RELIABILITY x FREQUENCY (i.e., two waveforms, one showing p on the y-axis, the other showing abs(t) on the y-axis, plotted against a frequency x-axis) WAS GENERATED AND LEFT OPEN BY THE PROGRAM, BUT DOES NOT APPEAR TO HAVE BEEN SAVED ANYWHERE. NEED TO TEST AGAIN ON A MULTIGROUP DATASET WITH KNOWN GROUP DIFFS TO REMEMBER WHAT THAT LOOKS LIKE IN THE PROGRAM, AND WHAT OUTPUT IS SAVED. A LOT OF MANUAL WORK HAPPENED IN THE MATLAB WORKSPACE LAST TIME I DID THIS ANALYSIS, SO SOME THINGS MAY NEED TO BE ADDED TO PSGPOWER.>

![image](https://user-images.githubusercontent.com/6626048/171055816-9c7cd290-9b1f-4896-aa04-b1590ff39538.png)
Figure 0.12 – Spectra (FieldTrip) output for a single subject, showing all selected channels separately, along with the across-channel average (black). For comparison, this is the same subject illustrated for the Spectra (EEGLAB) method in the above section. Note the increased frequency resolution throughout for the FieldTrip method compared to the EEGLAB method, especially for the sigma bump, which now has a more clearly double-peaked structure (for slow and fast spindles).

<ALSO NEED FIGURE EXAMPLES FOR THE ISA AGGREGATED PLOT, THE TRUE GAV PLOT, AND WHATEVER CBPA OUTPUT IS ACTUALLY SAVED.>

## Power (Hilbert)
The Power (Hilbert) module extracts band-specific time-domain amplitude envelopes from your EEG data using the filter-Hilbert method, then performs channel-specific artifact detection and marking of the envelopes. For an introductory overview of the filter-Hilbert method in general, see the excellent “lecturelet” from Mike X. Cohen at https://mikexcohen.com/lecturelets/firfilter/firfilter.html. Mike’s videos are hands-down the best resource online for self-guided learning about EEG signal processing, and I would heartily recommend his videos on any topic you are interested in.

![image](https://user-images.githubusercontent.com/6626048/171055913-fce32808-666b-420d-87c9-1e02cd5c283f.png)

Figure 0.13

The output of the filter-Hilbert method is conceptually similar to that of other methods for assessing amplitude within a given frequency band (e.g., generating an amplitude spectrum using Welch’s method and averaging the spectrum within the band of interest). However, the main advantages of the filter-Hilbert method are that 1) it fully preserves timing information, and 2) it allows tailoring filter charateristics to each band of interest. So, you can do things like excise certain time regions (e.g., N1 sleep, rolling eye movements) and concatenate the remaining EEG before averaging across time, in a manner that would cause problems for windowed FFT calculation (i.e., Welch’s method). Additionally, because filter-Hilbert creates an amplitude envelope across the entire sleep bout, it is helpful for analyzing the dynamics of sleep microstructure. 

**NOTE: For a published, citable discussion of why we often use the filter-Hilbert method for sleep PSG analyses in the SNL (as opposed to more common methods like Welch’s), see the open peer review history (https://publons.com/publon/49465856/) for our manuscript “Ageing-related changes in nap neuroscillatory activity are mediated and moderated by grey matter volume”. Specifically, see the author response to the second minor point of Reviewer #2 (reproduced below in italics):**

_“Using the filter-Hilbert method to compute time-domain EEG amplitude within specified bands offers multiple advantages for our workflow compared to other methods of estimating EEG amplitude/power, e.g. the short-time Fourier transform method or similar time-windowed approaches. The primary advantage is that the filter-Hilbert method provides a full temporal resolution amplitude time series across the entire recording at each electrode. Starting from this full temporal resolution vector facilitates artifact excision from the amplitude time series in a manner more precise than is allowed by a temporally smeared time series of spectral amplitudes (e.g., from windowed FFT). Additionally, working with full temporal resolution amplitude envelopes also simplifies extracting temporal segments of sleep macrostructure, as there is no smearing over temporal boundaries as would be produced by a windowed FFT method. We apply this to separate out and concatenate temporal epochs of the first 60 min of N2/N3 sleep, which considers the temporal macrostructure of sleep EEG in a manner facilitated by the filter-Hilbert method._

_Ultimately, we posit that more common time-windowed spectral amplitude measures (e.g., short-time Fourier transform), and less common frequency-windowed temporal amplitude measures (e.g., filter-Hilbert), are equally valid for assessing EEG. However, we find that in practice the former favors frequency resolution and the latter favors temporal resolution. Though in the current manuscript we do ultimately collapse over the temporal microstructure of the EEG data for statistical analyses, working with a fully temporally precise representation of the data during intermediate pre-processing steps facilitates our workflow, while still providing a sufficient level of frequency resolution via band-optimized filter designs. We have added a brief description of this reasoning to Section 2.4.3 (first paragraph [pg. 14]).“_

![image](https://user-images.githubusercontent.com/6626048/171055935-7d8bb363-8bfe-4b35-b07c-6391c4333bed.png)

Figure 0.14 – GUI Step 3.

The Power (Hilbert) module determines which frequency bands to extract amplitude envelopes for based on your input in Step 3 of the PSGpower GUI, shown in Figure ??. For each frequency band you can either use the default recommended frequency boundaries, or supply your own. You may especially want to supply your own if working with developmental or special populations, or if you are following up on research from another lab that uses specific frequency ranges. The ranges supplied as defaults are roughly a consensus in the field for adults, but boundaries of these ranges do differ from group to group. Note that an exception is “subdelta”, which is not commonly considered in the sleep field, at least with that name; sometimes activity in this range is referred to as the slow oscillation (SO) or even cyclic alternating pattern (CAP).

You can use Step 3 to specify custom μV thresholds over which to detect and mark artifacts using EEGLAB’s Extreme Value Detection tool. Any sections of a channel’s recording with absolute value exceeding the μV threshold supplied here after bandpass filtering will be considered artifact, and marked as such. Note however that these artifactual regions are NOT excised from the recordings at this step.

You can also use the Sleep Stage checkboxes in Step 3 to extract an envelope over only certain sleep stages. However, it is generally advised to include all sleep stages when running Power (Hilbert), regardless of what sleep-stage-specific hypotheses you may have. This is because the amplitude envelopes generated by Power (Hilbert) are not quantified for statistical analyses until you run the separate Envelope Viewer module, in which you can also specify certain sleep stage combinations to measure. By including all sleep stages when running Power (Hilbert), the more time-consuming computational step, you can then run Envelope Viewer multiple times to ask different sleep stage questions (e.g., how does N2/N3 combined compare to just N3) without having to re-run the Power (Hilbert) module each time.

Additionally, there are a few parameter options in the Power (Hilbert) tab in the PSGpower_GUI (Figure ???). Here, you can choose:

1) Whether you want to generate new envelope files or load existing envelopes. The general use of this module is to generate new envelopes each time, but if you need to regenerate the “*envelq*.mat” simple measurement output file for some reason you could load existing envelopes to recreate that output file using this setting.

2) Whether you want to use Ahren’s hardcoded finite impulse response (FIR) filter order default of 164 for the theta, alpha, and sigma frequency bands, or to use Mike X. Cohen’s general rule of thumb for filter order for a given frequency band, which is (order = 3 * (sampling rate / minimum frequency)). The beta and low gamma bands are hardcoded to always use an FIR filter with order determined by Cohen’s rule of thumb, and the subdelta, delta, “sleep”, and “full“ bands are hardcoded to always use a 2nd order Butterworth infinite impulse response (IIR) filter.

3) Whether or not to apply a 10 Hz lowpass filter to the amplitude envelopes after they are generated. This was an approach to smoothing/reducing artifacts that I toyed around with in the early days of PSGpower, but it does distort the data so I would recommend against using it. The better approach is to perform any necessary individualized data cleaning steps prior to extracting the amplitude envelopes. 

Power (Hilbert) automatically detects and marks artifacts prior to envelope extraction using extreme value criteria that Ahren titrated over multiple young adult sleep EEG datasets, and can excise these artifacts prior to calculating statistics in the Envelope Viewer module if requested. Additionally, individualized artifact handling can be performed by including the experiment- or participant-specific data cleaning code in your custom Preprocessing Settings text file. As a reminder, the Preprocessing Settings file can contain any EEGLAB, ERPLAB, or base MATLAB code that you wish to use, so the EEGLAB and ERPLAB artifact tutorial pages could give useful guidance on what tools you might want to apply here.
4) What type of filter should be used for the theta frequency band. Ahren spent a long time trying out different theta filtering approaches to find a way that balanced heavily reducing the huge spectrally adjacent delta amplitude with not accidentally squashing the theta signal. The final recommended approach (titrated based on young and older adult nap sleep data) is a Chebyshev type II filter requiring ≥ 20 dB attenuation in the stopband (minimum frequency to 1 Hz higher than the maximum frequency specified for theta in Step 3) and ≤ 2 dB attenuation in the passband (0.5 Hz higher than the minimum frequency to the maximum frequency specified for theta in Step 3). This filter is referred to as ‘cheby2’ in the PSGpower GUI. There are also legacy options for ‘cheby1’ (a Chebyshev type I filter: this will suppress the stopband [i.e., delta] even harder, but at the expense of passband ripple), and ‘fir’ (164th order FIR filter. Same as what is used for sigma, but not very effective at isolating theta in my experience).

This is extremely conceptually important for sleep EEG data, as suboptimal theta filtering characteristics will allow the delta signal to leak into your theta measures, artificially making theta appear to act as “delta Jr.” in your analyses. In fact, theta is often not examined in NREM sleep in the literature, and when it is it is often heavily correlated with delta; it is possible that this correlation reflects poor theta isolation due to suboptimal filter choices. For what it’s worth, Ahren’s optimized theta filtering approach revealed novel and robust findings relating NREM theta to memory consolidation in the one manuscript in which we have applied it ([Fitzroy, Kainec, Seo, & Spencer (2021a); Neurobiol. Learn. Mem.](https://doi.org/10.1016/j.nlm.2021.107508)), which is a fairly uncommon finding.

### Output
The primary outputs of the Power (Hilbert) module are band-specific, filtered, envelope-extracted transformations of your original PSG recording, in EEGLAB format (.set/.fdt pairs). These transformations are saved in ::YourDataDirectory::/SETs/. Information about each transformation is stored in the filename, in the format [PID]_[referencestatus]_[band].set. For example, extracting delta and sigma envelopes for participant SRTOT_01 generates the following transformation files: 

SRTOT_01_reref_delta.set
SRTOT_01_reref_delta.fdt
SRTOT_01_reref_sigma.set
SRTOT_01_reref_sigma.fdt

Each of these transformation files is effectively a copy of your original recording and will have the same file size, which can add up quickly if you have limited storage space (e.g., you are on a network share), so keep that in mind when choosing where to place your data when running Power (Hilbert).

Power (Hilbert) also saves rudimentary measurements of the extracted envelopes as .mat files in ::YourDataDirectory::/Output/envelope_NoLP (or envelope_LP if you apply a lowpass filter to the envelopes). Each of these files contains a structure called ‘envelq’, which includes the participant ID, and for each channel, the channel label, the sum of the non-artifactual sections of the rectified (i.e., absolute value) envelope for that channel (‘rectint’ field), the total number of samples in the recording (‘totalpnts’ field), the total number of non-artifact samples in the recording (‘cleanpnts’ field), and the “amplitude density” of the envelope (rectint / cleanpnts; ‘normrectint’ field).

Though the rudimentary measures provided in the .mat files generated by Power (Hilbert) can be useful, for more flexible consideration of the envelopes, including the ability to visualize them for quality control and take multiple different types of measures, it is recommended to run the Envelope Viewer module after running Power (Hilbert).

## Power (newtimef)
The Power (newtimef) module uses EEGLAB’s ‘newtimef’ function to generate 2-dimensional time-frequency (TF) representations of the 1-dimensional EEG waveforms in your sleep recordings. The resulting TF representations, which can also be called neural spectrograms, are similar in appearance and concept to the multitaper spectrograms most prominently used for sleep EEG by the Prerau group (see https://prerau.bwh.harvard.edu/ for publications and tutorials). If you have ever worked with auditory spectrograms the concept is identical; in both cases you end up with a 2D image showing power as pixel color or intensity along the grid of time on the x-axis and frequency on the y-axis. This structure can highlight the dynamics of frequency specific activity, such as a relative dominance of spindle/sigma activity vs. that of delta activity; for sleep EEG this drastically improves the “glanceability” of sleep macrostructure.

The difference between the TF spectrograms generated by Prerau et al. and those generated by PSGpower are the spectral decomposition technique. Prerau et al. use a multitaper technique based on discrete prolate spheroidal sequences (DPSS), whereas PSGpower uses EEGLAB’s wavelet-based method for spectral decomposition. The difference in output is more of inches than of feet, although searching the web for ‘dpss vs. wavelet’ or ‘multitaper vs. wavelet’ will demonstrate that some researchers have very strong feelings about those inches.

![image](https://user-images.githubusercontent.com/6626048/171056000-c4d7212f-444c-4185-8680-ec3c65ef718c.png)
<RECOMMENDED TO RUN Power (newtimef) METHOD OVER THE WHOLE RECORDING, SO CLICK THE ‘All Stages’ BUTTON IN STEP 3 TO RESET STAGE SELECTIONS BEFORE RUNNING. OTHER CHOICES ARE POSSIBLE, BUT NOT ADVISED.>

## Spindle Detection (Ferrarelli)
The Spindle Detection (Ferrarelli) module automatically detects sleep spindles in your recordings, using an algorithm originally described in [Ferrarelli et al. 2007 J Am Psychiatry](https://doi.org/10.1176/ajp.2007.164.3.483). The initial codebase for this module was provided to the Somneuro Lab in 2016 by the Sleep and Development Lab at CU Boulder, who presumably received the code from Ferrarelli (potentially through another third party).

![image](https://user-images.githubusercontent.com/6626048/171056045-db72111b-5be7-4607-a8bf-6479a44674fe.png)
At a high level, the Spindle Detection (Ferrarelli) module performs the following steps for each channel in your recordings:

1)  Bandpass filter the data to the sigma band, defined as 11 - 15 Hz per Ferrarelli’s original implementation, using a Chebyshev Type II filter. The Chebyshev Type II filter is defined with passband boundaries [11 15], and stopband boundaries [10 16]. In other words, 10-11 Hz and 15-16 Hz are rolloff regions of the filter, within which amplitude is decreased but not reduced to zero. 

_(Programmer’s note: The GUI currently suggests that the sigma band and sleep stages within it are changeable for Ferrarelli, whereas they are actually both hardcoded. I need to either write code to enable changing these settings, or grey out the options when selecting the Ferrarelli tab or dropdown option.)_

2) Rectify the filtered data. I.e., take the absolute value of each sample of the filtered signal, converting the signal to magnitude without regard to electrical polarity (positive/negative).

3) Create a peak index “envelope” of the rectified filtered channel signal by identifying peaks (zero-crossings of the channel derivative). Note that the resulting “envelope” is not a true envelope of the type generated by the Power (Hilbert) module, but rather a concatenation of amplitude peaks not in the original time domain of the channel recording.

4) Identify spindle peaks using the thresholds specified in the GUI. If requested, plot the results of the spindle detection for the current channel as a Figure (for example, see ???).

5) For each spindle peak that also has an identifiable onset and offset, take several measurements (onset time, offset time, peak amplitude, peak time, amplitude slope from onset to peak [uV/sec], frequency, integrated amplitude, 30s epoch, 6s epoch, sleep stage containing the spindle), store these measures in a structure named Spindles.

After spindles have been detected and quantified in all channels, the Spindles structure containing measures from all channels is saved as a .mat file in ::DataDir::/Output/bldr_spindles. 

![image](https://user-images.githubusercontent.com/6626048/171056076-4afab8f1-0009-4d70-961f-a2d9c07893ee.png)

Figure 15 – Example Ferrarelli visualization. Participant ID and current channel label are shown in the plot title. The grey trace is the full original channel recording, the dark blue trace is NREM2+ samples only of this recording. The bandpass filtered signal is plotted in green, with the rectified version overlaid in dotted black; these traces are not visible at this level of zoom however, because they are both obscured by the markers indicating the peak index “Envelope” (red), the peaks of the peak index “Envelope” (black), the troughs of the peak index “Envelope” (cyan), and identified spindle peaks (black squares). For a zoomed-in view of the rectified filtered signal showing these markers in more detail, see Figure ??.

![image](https://user-images.githubusercontent.com/6626048/171056100-3bde26b6-f3d5-4b65-8e16-27f4a8f718df.png)

Figure 16 - Sample zoomed-in section of the filtered (green) and rectified (dotted black) traces from the Ferrarelli visualization shown in Figure ??. Markers show the peak index “Envelope” (red), the peaks of the peak index “Envelope” (black), the troughs of the peak index “Envelope” (cyan), and identified spindle peaks (black squares).

### Run-time options
Like other PSGpower modules, Spindle Detection (Ferrarelli) allows you to set run-time options using the GUI tab in Step 2. 

### Thresholds
The most algorithmically consequential run-time settings are the Lower and Upper thresholds. These parameters are channel-mean-relative thresholds for detecting spindle peaks (Upper Threshold; UT) and onsets/offsets (Lower Threshold; LT). Using detection thresholds that are proportional to the channel mean helps the algorithm work similarly across individuals. Proportional thresholds also theoretically help the algorithm work similarly well across different electrode locations, despite the known scalp topography differences of sleep spindles (e.g., Fitzroy et al. 2021 Eur J Neuro). In my anecdotal experience the Ferrarelli algorithm still works best at electrode sites where spindles are largest in amplitude, and the efficacy of this algorithm does differ across electrode sites; but, the use of mean-relative-thresholds likely reduces that to some extent.

The Upper Threshold is the value (in number of times the channel mean) that the bandpass-filtered and rectified channel amplitude needs to increase above for a spindle peak to be detected. In other words, a UT setting of 8 means that any spikes in channel amplitude larger than 8 times the mean of that channel will be identified as a spindle peak. 

The Lower Threshold is the value (in number of times the channel mean) that the bandpass-filtered and rectified channel amplitude must fall below before and after the detection of a spindle peak to mark the onset and offset of that spindle. So, an LT setting of 2 means that for each detected spindle peak, the first preceding and following times at which the channel amplitude decreases to less than two times the mean of the total channel will be identified as the spindle onset and offset, respectively.

_(Programmer’s note: This is how Ferrarelli describes the upper threshold, but I’m fairly certain the code works differently. To my read, the upper threshold is a multiple of the mean of NREM2+ samples only, not the whole channel as Ferrarelli reports.)_
 
_(Programmer’s note 2: This is how Ferrarelli describes the lower threshold, but I’m fairly certain the code works differently. To my read, the lower threshold is a multiple of the “mode” amplitude of the peaks index “envelope” during NREM2+ sleep only, where mode is defined as the center amplitude of the most populated bin in a 120-bin histogram.)_

### Resample to 128 Hz?
You can use this checkbox to indicate whether or not to resample your data to 128 Hz prior to filtering. The original script provided to SNL by the CU Boulder Sleep and Development Lab always resampled to 128 Hz for compatibility with the filter design. Ahren at SNL modified the filter design to work across data with different sampling rates, so this resampling step is no longer necessary, but can be invoked for compatibility with CU Boulder if desired.

### Draw stages of waveform?
You can use this checkbox to indicate whether or not to plot visualizations of the spindle detection process for each channel as it is processed (e.g., Figures XX and YY), which can be very helpful for assessing the autodetection quality. This is always a smart step for quality control. Depending on how many channels and participants you are running however, you may want to turn these visualizations off when performing batch processing. The images wait for 3 seconds each before moving on to the next one, so they do not require input for your batch process to continue, but if you do not disable plotting you may find several hundred plots when your batch script is complete if you are using high-density data. 

### Lowpass sigma “Envelope”?
You can use this checkbox to indicate whether or not to perform a 2 Hz low-pass filter on the peak index “Envelope” created by the Ferrarelli algorithm before detecting spindle peaks. This is not generally recommended, but was implemented by Ahren as an approach to reducing the multicounting of single spindle events in one pilot developmental dataset, and may be useful in limited other circumstances. (Note: The reason this option is not generally recommended is that applying a filter to the peak index "Envelope" assumes that the "Envelope" is an evenly-sampled time series, which it is not. The “Envelope” is better described as a vector of autodetected peaks in the filtered and rectified signal, and it is therefore not in the same time domain as the original filtered and rectified EEG signal, and not evenly-sampled. However, because the narrowly bandpassed data have approximately regular peaks, in practice this issue does not necessarily destroy the data. Use with caution though, or preferably, not at all.) 

### Statistical output
The timing and other measured characteristics of the spindles autodetected using the Ferrarelli algorithm are collected across all channels in a structure called Spindles, which is saved to ::DataDir::/Output/bldr_spindles/ using the filename format [EEG filename]_Spindles.mat. One _Spindles.mat file is saved for each participant. The Spindles structure saved in this .mat file contains the following variables/measures:

Ep30sec = A vector identifying which 30 second epoch each detected spindle is in

Ep6sec = A vector identifying which 6 second epoch each detected spindle is in

scoring = A vector identifying which sleep stage each detected spindle is in

duration = A vector identifying the length of each detected spindle, in seconds

spiStart = A vector identifying onset time for each detected spindle, in seconds

spiEnd = A vector identifying offset time for each detected spindle, in seconds

maxAmp = A vector identifying peak amplitude for each detected spindle, in [units?] 

maxAmpTime = A vector identifying peak time for each detected spindle, in seconds

Frequency = A vector estimating the frequency of each detected spindle, in Hz
MATLAB code: num_envelope_points/2*targetfs/((spiend(j)-spistart(j)));

ISA = A vector containing the integrated amplitude for each detected spindle, in [units?]
MATLAB code: sum(RectifiedData(spistart(j):spiend(j)));

ISAs = A vector containing the integrated amplitude for each detected spindle, normalized to the duration of that spindle. [units?]
MATLAB code: spiintegratedamp./(spiend(1:nspi)-spistart(1:nspi));

slope = A vector containing the onset-to-peak amplitude slope for each detected spindle, in μV/sec

chan = The current electrode label

subject = The current EEG filename

density = The NREM “spindle density” observed at the current channel, in number of spindles per minute of NREM2+ sleep. 
MATLAB code: length(Spindles(ch).spiStart)/ ((length(nremsamples)/EEG.srate)/60);

### Helper scripts
A few rough but potentially helpful scripts for working with the _Spindles.mat output files created by the Spindle Detection (Ferrarelli) module are distributed with PSGpower, in the /helpertools/ subdirectory. These may at some point be integrated into the PSGpower GUI, but in the meantime, they are usable as standalone scripts. Three helper scripts are included:

SpindleOnsetViewer.m: This script allows you to view the onsets of the Ferrarelli-autodetected spindles overlaid over the original EEG file, using EEGLAB’s waveform viewer tool (eegplot). You can choose which electrode’s autodetection to view. (Note: As of right now, this script only works for .edf format EEG files. This could be easily fixed by pulling this script in to PSGpower as a module, or potentially a button-activated function in the Ferrarelli tab. I will try to do this soon, but documentation here in the meantime is good. – ABF 2022-03-21)

Spindle_Remover.m: This script can help you remove spindles from the saved output by their ordinal positions. So, if you have viewed the output of Spindle Detection (Ferrarelli) for a given participant recording and decided that the 4th, 32nd, and 51st spindles that were detected are actually not spindles (but were instead, e.g., spike artifacts), you can change the definition of the vector ‘kill’ in this script to: kill = [4, 32, 51]. To run this script, first load the appropriate _Spindles.mat file into the MATLAB workspace (you can drag and drop the .mat file directly into the Workspace panel of MATLAB), then edit the kill vector manually in the script, then run the script. The output of this script is a .csv file reporting the onset times, offset times, frequencies, and peak amplitudes for each spindle that you did not delete. This output .csv file is saved in the current MATLAB directory with the naming convention {PID]_[channel]_Spindles.csv. (Note: This script does not adjust the density output measure to reflect the reduced number of spindles. But, given that it does not save a new _Spindles.mat file, and rather creates a new .csv output file with a limited number of dependent variables, this does not create errors.)

PSGpower_bldrcollate: This script aggregates spindle measures across spindles within each channel, and saves the output to a .csv file suitable for basic statistical analyses. For each channel, spindle count and density are collated with the across-spindle means and standard deviations for spindle peak amplitude (maxAmp), frequency, normalized integrated amplitude (ISAs), and duration. The output is saved as a .csv file starting with ‘AutoSpindle_’. (Note: This is an old script hardcoded for only a handful of early experiments. Until it is implemented into the PSGpower frontend, it is not ready for turnkey use with other experiments. However, a savvy user can read the script and see the places to edit to reflect their experiment if desired. – ABF 2022-03-21)

## Envelope Viewer
The Envelope Viewer module visualizes and quantifies amplitude envelopes previously created and saved using the Power (Hilbert) module. Because Power (Hilbert) is computationally expensive and can take a long time to run, having Envelope Viewer as a separate module allows you to ask multiple hypotheses using your envelope data more efficiently, without having to re-extract envelopes each time.

The Envelope Viewer tab is dynamic, hiding and showing different options as certain choices are made. Figure X shows the full panel with all options visible; at any given time you will only see a subset of these options.

![image](https://user-images.githubusercontent.com/6626048/171056158-a497e5c8-deca-4db4-b622-840552b2e019.png)

Figure 0.17

### Averaging mode
Envelope Viewer has two very different modes for viewing and quantifying the envelopes output by Power (Hilbert). You can either: 1) average across all (or a subset) of the electrodes in the recording to create a single time-domain envelope waveform per participant/condition (average across ‘chans’; Figure ??), or 2) average across all (or a subset) of the time in the recording to create a single envelope scalp map per participant/condition (average across ‘time’; Figure ??). These options can be selected between using the radio button titled “Average envelopes across:”.

If you choose to average across channels, after clicking the Analyze button a pop-up menu will allow you to select which channels to average across. If you choose to average across time, you can input a time interval to average across in the GUI boxes labeled “What time interval...” (or enter 999 in either input box to average across the entire recording). Importantly, the time interval selection specified in the Envelope Viewer GUI tab comes AFTER any changes to sleep stages requested in Step 3. This means that by using these options in combination, you can quantify your envelopes in complex ways like “mean delta amplitude in the first 60 minutes of N2 or N3 sleep”, or “mean theta amplitude in the second 30 minutes of REM sleep”.

**NOTE: The Envelope Viewer module defines chronological time as “hours since sleep onset” for viewing and quantifying envelopes, rather than as “hours since recording start”. Sleep onset is defined as the first of these two occurrences: 1) onset of the first N2/N3/REM epoch in the recording, or 2) onset of the first N1 epoch that is followed by another sleep stage without intervening wake. So, if the stage sequence is W-N1-N1-N1-N2, sleep onset would be epoch 2, but if it were W-N1-N1-W-N1-N2, sleep onset would be epoch 5.**

![image](https://user-images.githubusercontent.com/6626048/171056186-6528ff79-74c2-4731-a368-6f27552f88b3.png)

Figure 18 – Example channel-averaged delta amplitude envelope. In this example, the envelope was averaged across 12 frontocentral channels (FC1, FC2, F7, F8, F3, F4, CP5, CP6, C3, C4, CP1, CP2). Envelope Viewer includes a raster hypnogram above each channel-averaged envelope for convenience: N1 = cyan, N2 = grey, N3 = blue, REM = green, Wake = white.

![image](https://user-images.githubusercontent.com/6626048/171056203-b54da21a-6314-4412-83ee-3151a09a1867.png)

Figure 19 – Example time-averaged delta amplitude envelope, for the same participant shown in Figure 16. In this example, the envelope was averaged across the first 60 minutes of N2 or N3 sleep in the recording.

### Artifact options
In the Envelope Viewer GUI tab, you can choose between removing your marked artifacts entirely (RECOMMENDED), or attempting to correct them through smoothing, filtering, and/or baselining (MAY BE USEFUL IN LIMITED CIRCUMSTANCES). 

To exclude regions marked as artifact by Power (Hilbert) during envelope visualization and statistic extraction, check the box labeled “Mark artifactual samples as NaN?”. THIS IS THE RECOMMENDED WAY TO HANDLE ENVELOPE ARTIFACTS. This option sets all artifact regions to NaN (Not a Number), effectively blanking that section of the envelope. The NaN sections show up as blank sections in the viewed envelopes, so the time axis of the sleep bout remains intact. However, the NaN regions will be ignored by the various methods of statistic extraction employed by Envelope Viewer.

Alternatively, you can choose to apply either a moving-windowed median smoother (‘smoothed’) or low-cutoff lowpass filter (‘lowlp’) to your envelopes. These options can be selected from the drop-down list titled “What artifact handling method should be used?”, and may be helpful if you have a lot of spike artifacts in your envelopes (e.g., the spikes evident at ~1.75 and ~6.2 hours in Figure ??). The median smoother replaces each sample of the envelope with the median of a surrounding temporal window of user-specified length; because the windows for adjacent samples overlap, this gives the envelope a nice smoothed appearance.  (Programmer’s note: There is another case in the code for this switch named ‘stdev’, which sets any regions greater than 20 SDs beyond the envelope mean to NaN. Elevate this to GUI? Or delete the option?)

The median smoother is also useful for viewing macro-level characteristics of the envelopes, by smoothing over a broad window (e.g., 90 sec). For example, compare Figures XX and YY; in Figure YY the ramping of delta into each N3 bout is more clear.

![image](https://user-images.githubusercontent.com/6626048/171056224-3850cd2b-c8f4-4b27-b787-2251385f2354.png)

Figure 20 – Example channel-averaged envelope for the same participant and 12 channels illustrated in Figure XX, but with 90-second-window median smoother applied.

![image](https://user-images.githubusercontent.com/6626048/171056246-2d469f0d-6bae-426a-a05d-fa6bd5a6cf61.png)

Figure 21 – Example channel-averaged envelope for the same participant and 12 channels illustrated in Figure XX, but with low-cutoff lowpass filter (lowlp option) applied.

Under certain rare circumstances, you may want to apply a global baseline to your envelopes (i.e., subtract the envelope mean from each sample), or a local baseline in a moving-window fashion (i.e., subtract the current window mean from each sample in the window). These baselining approaches may be helpful if you have an artifactually high noise floor in your envelopes (the envelopes appear to be floating above the x-axis), or if you are interested in temporally local changes in the amplitude envelope. To apply either of these baseline options, check the appropriate box in the Envelope Viewer GUI tab. If you opt to apply a local baseline, you can also set the length of the moving window in the GUI. Note however, these baseline options DEFINITELY distort the data, and should not be used unless you understand how they distort your data and what the ramifications are for interpretation!

### Other options
In addition to the averaging and artifact handling options, there are some basic Envelope Viewer settings selectable in the GUI tab. 

Theta Filter Mode: If working with theta envelopes you can use the Theta Filter Mode dropdown list to choose which filtered envelopes to load (FIR, cheby1, cheby2, none). The choice you make here determines which envelopes are loaded from disk, so if Power (Hilbert) has run multiple times and created theta envelopes using different filter options, make sure to take care when choosing what to load in Envelope Viewer. 

Collate or load envelopes?: This radio button specifies whether new within-participant-averaged envelopes should be created using the current GUI settings and collated across participants, or a file containing previously averaged and collated envelopes should be loaded. If you choose to load a previously collated envelopes file, GUI prompts will appear after you click the Analyze button asking which file (and which of the bands contained within the file) to load. The main use of this is to save time by reloading envelopes that you previously quantified by sleep stage to quantify again by hour of the recording, or vice-versa. Otherwise it would be recommended to collate a new averaged envelopes file each time you run Envelope Viewer.

What envelope type?: This radio button selects between plotting and quantifying amplitude envelopes (which are the output of Power (Hilbert)), or first converting to power envelopes. Power simply equals amplitude squared, so power envelopes are generally larger and have accentuated peaks relative to amplitude envelopes (compare Figures XX/YY). Note that power envelope peaks will be accentuated whether they are signal or noise, so consider that in your choice and interpretation- and always view your data to evaluate your choices.

![image](https://user-images.githubusercontent.com/6626048/171056278-f7b4e200-bd0d-4cf0-ad69-1539a25f67b5.png)
Figure 22 – Example channel-averaged power envelope for the same participant and 12 channels used for the amplitude envelope illustrated in Figure XX.

Quantify envelopes: This radio button selects whether the statistical output saved by Envelope Viewer quantifies the envelopes separately by hour (e.g., Hour 1 amplitude, Hour 2 amplitude, Hour 3 amplitude…) or separately by stage (e.g., N1 amplitude, N2 amplitude, N3 amplitude…).

Omit empty plots: If you have participants with missing conditions or otherwise empty data, you can check this checkbox to not plot or quantify those participants. Note: this option has been buggy from the start, and despite my repeated efforts to fix it, it always seems to find some new way to break. So, probably better to avoid using it.

Running Envelope Viewer: When you start the Envelope Viewer module by clicking the Analyze button in the GUI, it first asks if you want to add a suffix (e.g. “_proc1”, “_proc2”, “_smoothed”) to the output envelope filenames. This is very useful for saving and distinguishing multiple batches run on the same day, as the default option adds only today’s date to the filename and will overwrite other files in the same folder with the same name. (Programmer’s note: this is only for collate new. Loading a previous file currently sets this suffix to blank- I need to implement loading this suffix from the previous save as well. – ABF 2022-03-09)

Envelope Viewer then pops up a series of dialogs to determine the rest of the viewing and statistical options. These dialogs differ depending on whether you are creating channel-averaged (waveform) or time-averaged (scalp map) envelopes.

Running Envelope Viewer in channel-averaged envelope (i.e., waveform) mode: 

1) A dialog appears to select which channels to average, view, and quantify. 

**NOTE: The channel indices != channel names issue described for other channel chooser dialogs should not apply here, because for each participant channel numbers are identified by searching the list of channels for the channels requested in the first participant. This could create silent errors though if some of the channels are labelled differently- for all participants other than the first, the across-channel average will contain only the channels that have labels selected in the dialog box for the first participant. In other words, if you request [FCz, Cz, P1, P2] in the first subject, and Cz is named “CZ-REF” in the second subject, the second subject average will contain only [FCz, P1, P2]. Note also that as of 2022-03-07, the actual electrodes used for each participant are output to the command line and therefore stored in the saved penviewer diary log. Prior to 2022-03-07 this output was the intended channels, not the actual per participant channels, so unfortunately previous logs can’t be trusted.**

2) If loading previously collated envelopes a pop-up dialog asks which bands should be loaded from the requested file.

3) Interactive plots of the channel-averaged envelope for each participant are plotted. In the interactive plots you can click on each individual envelope to zoom in, and then again to zoom back out.

4) Statistics are measured and written out to disk. Channel-averaged envelope statistics are calculated either for each sleep stage (ByStage) or for each hour of the recording (ByHour), depending on which option was selected in the GUI.

A.	Statistics by sleep stage option (ByStage):
The ByStage statistical output option creates one .csv file for each frequency band you are working with, in ::DataDir::/EEG_GroupOutput/envelope/. The naming convention for these files is:

“EnvStgMeas_[BAND]_[AMP/POW]_[CHANS]_LBl[local baseline Y/N]_ GBl[global baseline Y/N]_AR[AR-NAN Y/N]_Smth[clnmeth]_[DATE]_ [suffix].csv”

Within each of these .csv files, output statistics are structured in wide format (i.e., each participant is given a row, and each measure is given a column). For each participant, the following basic information is output first: participant ID (PID), sampling rate of the envelope (srate), frequency band of the envelope (freqband), channels that were included in the across-channel average (chans), and whether the envelope shows amplitude or power (envtype). 

For each sleep stage individually (N1, N2, N3, REM [R], wake [W]), and for N2 and N3 sleep considered together as a unit (N2N3), the following statistics are output: 

nsamps = The number of envelope samples in the specified sleep stage(s). 
MATLAB code: length(n1samps);

nsampsar = The number of non-artifact envelope samples in the specified sleep stage(s).
MATLAB code: length(find(isnan(toplot(n1samps))));

IntPow = The sum of all non-artifact envelope samples in the specified sleep stage. This measure reflects both envelope magnitude within the sleep stage, and amount of time spent in the sleep stage. In this way it is akin to the Slow Wave Energy (SWE) metric used by some research groups (e.g., [Tarokh, Van Reen, Achermann, & Carskadon (2021) J Sleep Res](https://doi.org/10.1111/jsr.13295)). NOTE: The absolute value of this measure is heavily affected by the recording sampling rate, because more samples == higher sum of samples. The size of this measure should therefore not be interpreted directly or compared across datasets (or recording equipment types) without accounting for sampling rate.
MATLAB code: nansum(toplot(n1samps));

NormIntPow = A time-normalized version of the “IntPow” measure, which has been divided by the cumulative length (in seconds) of non-artifact envelope in the specified sleep stage. In other words, the average sum of the non-artifact portions of the envelope per second. This could alternately be described as amplitude (or power) density.
MATLAB code: nansum(toplot(n1samps)) / (length(n1samps(~isnan(toplot(n1samps)))) / srate);

MeanPow = The mean of all non-artifact envelope samples in the specified sleep stage.
MATLAB code: nanmean(toplot(n1samps));

MedianPow = The median of all non-artifact envelope samples in the specified sleep stage.
MATLAB code: nanmedian(toplot(n1samps));

SDPow = The standard deviation across all non-artifact envelope samples in the specified sleep stage.
MATLAB code: nanstd(toplot(n1samps));

B.	Statistics by hour of the recording option (ByHour):
The ByHour statistical output option creates separate .csv files for each combination of frequency band and measure (mean, Int, NormInt), as well as .csv files reporting minutes spent in each sleep stage. These .csv files all report measures separately within each hour of the recording. (NOTE: This is functional for recordings up to 24 hours long. If you have somehow managed to load a 24+ hour plus recording into MATLAB, I will assume you have the technical ability to modify this code to work with your data. – ABF)

The statistics output by the ByHour option are as follows:

Ints = The sum of all non-artifact envelope samples within each hour of the recording.
MATLAB code: outints{b}{f,s} = sum(curhourdata, 'omitnan');

NormInts = A time-normalized version of the “Ints” measure, which has been divided by the cumulative length (in seconds) of non-artifact envelope in each hour. In other words, the average sum of the non-artifact portions of the envelope per second for each hour. This could alternately be described as amplitude (or power) density.
MATLAB code: outnormints{b}{f,s} = outints{b}{f,s} / (length(curhourdata(~isnan(curhourdata)))/srate);

Means = The mean of all non-artifact envelope samples within each hour of the recording.
MATLAB code: outmeans{b}{f,s} = nanmean(curhourdata);

Running Envelope Viewer in time-averaged envelope (i.e., scalp map) mode:

1) A dialog will appear asking which one (or more) collated envelope files to load. You will be asked this even if you chose to create new collated files; to use your newly created file for statistics, just look for today’s date in the filename or ‘Date modified’ field. If more than one file is loaded, they can be compared using cluster-based permutation analyses (CBPA). If only one collated envelope file is chosen, a secondary dialog will ask whether you want to perform CBPA on two subcohorts within the one collated envelope file, or to not perform CBPA at all.

2) A dialog will ask whether or not to analyze topographically relative envelopes by dividing across all channels. Answering no will continue to use “absolute” (i.e., not topographically normalized) envelopes. See (e.g.) [Fitzroy et al., 2021 Eur J Neuro](https://doi.org/10.1111/ejn.15468) for details of the absolute vs. relative amplitudes produced by this module.

3) A dialog will ask which channels to include in scalp maps.

4) A dialog will next ask you to locate the appropriate channel locations (.ced) file for your data. If you do not have a .ced file, you can autodetect channel locations based on channel names by closing this dialog without selecting any files.

5) A dialog will ask which bands to load for the current collated file. If performing CBPA on subcohorts in the same collated file, this dialog will identify the current subcohort. If theta is among the loaded bands, you will also be asked which filtering approach to load for theta. Cancel the dialog to select ‘none’ as a hidden option. (Programmer’s note: I should carry this setting over from the previous script instead.)

NOTE: The following steps ([BANDLOOP] through [/BANDLOOP]) are performed once for each frequency band being analyzed.

[BANDLOOP]

6) A dialog will ask for a short name (e.g., “OA”, “YA”, “all”) to identify the first “group”. “Group” can mean the first of two collated files, the first of two subcohorts in a single collated file (if subCBPA was chosen), or the only cohort in a single collated file (if noCBPA was chosen). Do not include a leading underscore in your group name, as the module prepends one later when appropriate.

7) A dialog will next ask you to identify which participants from the first collated file are members of the first group.

8) Dialogs will next ask which frontal and occipital electrodes should be used to calculate the frontal/occipital (F/O) ratio (e.g., [LeBourgeois et al. 2019; NeuroImage](https://doi.org/10.1016/j.neuroimage.2019.05.072)).

9) Plots are generated of the time-averaged envelope (i.e., scalp map) for each participant, and the grand averaged time-averaged envelope for the first group. The individual scalp map plots are interactive; clicking on a scalp map will zoom in, then clicking again will zoom back out. NOTE: Scalp map clicking can be a little finicky due to how many layers topoplot plots. If you are having trouble getting the zoom to activate, try clicking in the ~Fz region of the scalp.

10) The time-averaged envelope (scalp map) data for each participant in the current frequency band are silently saved to disk in Fieldtrip’s ‘timelock’ data format, which can be directly imported into Brainstorm for later source estimation if desired. These files are saved to ::DataDir::/EEG_GroupOutput/envelope/topomaps. (Programmer’s note: These output files have two timepoints of data defined in them, which both contain the same averaged scalp map. This is a cheap hack to allow importing into Brainstorm, which refuses to load a Fieldtrip ‘timelock’ format datafile with a single timepoint.)

The grand average scalp map plot is saved to disk as both .fig and .png, in a subfolder of ::DataDir::/EEG_GroupOutput/envelope/ with an autogenerated name based on the collated file name (e.g., “figs_[CollatedFileName”). (Programmer’s note: Why isn’t the grid of ISAs saved as a figure? That would probably be useful for most…)

[/BANDLOOP]

11) If two collated envelope files were loaded, or if subCBPA was selected after loading one collated envelope file, steps 5 – 10 are then repeated for the second collated file or subcohort.

12) F/O ratio measures are saved to disk in ::DataDir::/EEG_GroupOutput/FOratio/ as a single .mat file with naming convention “FOratios_[Yes/No]SpatNorm_[DATE].csv”. This .mat file holds the ‘foratios’ structure, which contains the average amplitude in the F and O regions, and the F/O quotient, for all collated files, all frequency bands, and all participants in the current processing batch. These measures are also formatted into a .csv file saved in the same location, with an identical name.

NOTE: The following steps ([BANDLOOP2] through [/BANDLOOP2]) are performed once for each frequency band being analyzed.

[BANDLOOP2]

13) As a quick statistical sanity check, scalp maps are first created and plotted of the t and p values from separate unpaired two sample t-tests at each electrode. The t map is thresholded at p < 0.01.

14) The two groups (or subgroups) are compared using cluster-based permutation analysis (CBPA) over channels as implemented in the Fieldtrip function ‘ft_freqstatistics’. This CBPA uses a Monte Carlo method with 1000 iterations, a cluster-level alpha of 0.05, and a permutation-test-level alpha of 0.025 (reflecting the two-tailed nature of the underlying independent-samples t-tests). For a more detailed description of this CBPA, see Method Section 2.4.4 of [Fitzroy et al., 2021 Eur J Neuro](https://doi.org/10.1111/ejn.15468). 

The specific CBPA configuration settings sent to ft_freqstatistics are as follows (see https://www.fieldtriptoolbox.org/reference/ft_freqstatistics/ for detailed explanation of these parameters): 

cfg = [];
cfg.method = 'montecarlo';
cfg.statistic = 'ft_statfun_indepsamplesT';
cfg.correctm = 'cluster';
cfg.clusteralpha = 0.05;
cfg.clusterstatistic = 'maxsum';
cfg.minnbchan = 2;
cfg.neighbours = neighbours; %Defined earlier via triangulation
cfg.tail = 0;
cfg.clustertail = 0;
cfg.alpha = 0.025;
cfg.numrandomization = 1000;
cfg.ivar = 1;
            
design = zeros(1,size(ftg1.powspctrm,1)+size(ftg2.powspctrm,1));
design(1,1:size(ftg1.powspctrm,1)) = 1;
design(1,(size(ftg1.powspctrm,1)+1):(size(ftg1.powspctrm,1)+size(ftg2.powspctrm,1)))= 2;
cfg.design = design;

The results of this CBPA are saved as [BAND]_ftstats_[Yes/No]SpatNorm.mat in ::DataDir::/EEG_GroupOutput/envelope/figs_[CollatedFileNameHere]/. NOTE: because the Monte Carlo method involves random re-sampling, it is advised that if you perform CBPA for a manuscript (or other reproducible analysis) you manually make a copy of the ftstats output file and keep it with your manuscript files. This is because if you re-run PSGpower in the future and accidentally overwrite your ftstats output file, you will not be able to recover the exact results you reported in your manuscript. (Programmer’s note: should add a unique token or something, at least a date, to prevent future overwriting of unrecoverable Monte Carlo shuffles. Is there any way to store a reproducible version of the Monte Carlo shuffle?)

15) If significant difference clusters are found by CBPA, the clusters are plotted in three separate figures: one overlaid over the Group 1 grand average, one overlaid over the Group 2 grand average, and one overlaid over the Group 1 grand average – Group 2 grand average difference map. These CBPA figures are saved to disk in ::DataDir::/EEG_GroupOutput/envelope/figs_[CollatedFileNameHere]/, using the naming convention [BAND][GroupName][BAND]_[Yes/No]SpatNorm.[fig/png].

In these CBPA figures, cluster valence and reliability is indicated both in the figure title, and via electrode color. Electrodes in significant (p < 0.025) positive clusters are plotted in black, electrodes in significant negative clusters are plotted in red. Any marginal clusters present in the stats output are plotted in cyan (positive) or magenta (negative).

16) The Group 1 grand average – Group 2 grand average difference map is plotted again (without clusters) in EEGLAB’s topoplot style. This can be helpful for comparing electrode locations in the Fieldtrip figures against the EEGLAB style plot. (Programmer’s note: Need to finish checking whether a location distortion is occurring in the internal port to Fieldtrip style locations, and correct if so).

[/BANDLOOP2]

_Programmer’s note – should hide the “Quantify envelopes” option in the GUI when avgacross == time._

NOTES ON OUTPUT:
ENVW_CollateOrLoadEnvelopes: In addition to passing the ‘toview’ structure on to later scripts, this saves the collated envelopes to disk (if collatenew was chosen). This file is saved a single .mat file containing all participants processed in the current batch, and it is stored in ::DataDir::/EEG_GroupOutput/envelope/. The .mat file contains a single variable (‘toview’), and is named using the convention [outdir 'CollatedEnv_toview_' catbands_suf '_' truemeasure(1:3) '_' datestr(now, 'yyyy-mm-dd')...
        '_' avgacross 'avg', envoutsuffix, '.mat'], where catbands_suf is a string concatenating the first letter of each frequency band in the file. This is true for both averaging across channels, and across time.

ENVW_PlotAndQuantify: Plots the envelopes to screen as a figure. Does not currently save the figure anywhere. Extracts statistics of multiple kinds, writes to a .csv file in ::DataDir::/EEG_GroupOutput/envelope/.

# Step 3: Initialize frequency bands

![image](https://user-images.githubusercontent.com/6626048/171056524-e99e41b2-f951-4585-abba-394e8edc239b.png)

# Step 4: Optional settings

![image](https://user-images.githubusercontent.com/6626048/171056549-82c36b95-3971-47a2-867e-91cef03bcadb.png)

![image](https://user-images.githubusercontent.com/6626048/171056558-5927b7c1-5ae7-4d2d-b645-089c81855dc0.png)
