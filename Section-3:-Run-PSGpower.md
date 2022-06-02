# Launch PSGpower

Always start your work session by ensuring you have the most up-to-date version of PSGpower by pulling changes from the remote repository into your local copy before launching MATLAB. PSGpower is in active development, so using the most up-to-date version will ensure you have the most recent bug fixes and features. If you do not know how to pull and merge changes, read [this tutorial](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/keeping-your-local-repository-in-sync-with-github/syncing-your-branch) for Github Desktop, or [this help article](https://confluence.atlassian.com/sourcetreekb/commit-push-and-pull-a-repository-on-sourcetree-785616067.html) for Sourcetree.

When PSGpower is up-to-date, open MATLAB and navigate to your local PSGpower folder using either the Current Folder pane or the Address bar (red arrows in Fig 1). To launch PSGpower, you can either right-click “PSGpower_GUI.mlapp” in the Current Folder pane (highlighted in grey in Fig 1) and choose Run from the pop-up context menu, or type PSGpower_GUI at the command prompt (the >> prompt in the Command Window pane) and hit Enter.

**Add PSGpower to the MATLAB path (optional):** Click the ‘Set Path’ button under the Home toolbar tab in MATLAB. Click the ‘Add Folder…’ button, then navigate to your PSGpower directory and click ‘Select Folder’. Click ‘Save’ in the Set Path window to avoid having to take this step every time you launch MATLAB. Type PSGpower_GUI at the MATLAB command prompt, and press enter. If the path was edited correctly, PSGpower will open.

![image](https://user-images.githubusercontent.com/6626048/171438426-e97437ae-e1ca-49ff-a30c-2ba370cb23dd.png)

_**Figure 1 - MATLAB prior to launching PSGpower**_

# Step 1: Select your experiment and files

The PSGpower GUI is broken into four broad panels, representing four “Steps” in the analysis process. When you first launch PSGpower, only Step 1 (the top left panel) is visible. Use the Step 1 panel to tell PSGpower what experiment you are working on, and/or where your files are stored. 

If you have previously saved PSGpower run settings using the ‘Export PSGpower Parameters’ button, you can import them now (or at any later time) using the ‘Import PSGpower Parameters’ button. Parameters are also exported automatically as “::YourDataDirectory::/EEG_GroupOutput/logs/PSGpower Parameter Export_lastrun.mat” each time PSGpower is run (i.e., ‘Analyze’ is clicked), so even if you did not manually export them, you can import your last run settings to save time.

![image](https://user-images.githubusercontent.com/6626048/171054025-a902f3ca-450e-44d4-aa7e-7013e68bc114.png)

_**Figure 2 - PSGpower when first launched**_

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
Click the “Add directory for analysis” button to open a folder selection window. In this window, navigate to the single directory containing all your EEG/PSG files (in [.edf] or [.vhdr/.vmrk/.eeg] format) and all your sleep staging notation files (in [.txt] or [.mat] format). Remember, these files must all be stored in a single directory (no subdirectories), and the EEG/PSG and staging notation file for a single participant must have EXACTLY the same name other than the file extension (see Figs 3 and 4). When you have navigated to the correct folder, click “Select Folder”.

**NOTE: PSGpower previously hardcoded the ability to read EEG/PSG and staging notation data from participant-specific subdirectories for a handful of SNL studies. However, this approach is heavily specific on how the subdirectories are organized, so in the interest of broad compatibility PSGpower only officially supports the single directory (no subdirectories) data storage approach for new and external experiments (i.e., those using the “Custom” option). However, this option is clear in the PSGpower source code for the indicated studies, so if interested a future developer could expand this approach to be experiment-agnostic. Anyone interested in contributing to PSGpower development (now or in the future) should email ahren.fitzroy@gmail.com.**

![image](https://user-images.githubusercontent.com/6626048/171055240-dc41e18b-6a98-487b-b3e4-dd0c705513f3.png)

_**Figure 3 - This will crash PSGpower, why? Answer: The staging .mat files all include ‘_KGR’ in the filename, whereas the EEG files do not.**_

![image](https://user-images.githubusercontent.com/6626048/171055305-734d2575-4ab6-47f4-a124-c546f4c1d6fa.png)

_**Figure 4 - This will not crash PSGpower, why? Answer: The staging .mat files have the same filenames as the EEG files, other than the file extensions, for all participants.**_

**NOTE: If the recordings in your dataset do not all share the same parameters, e.g. some datasets were collected using an Embletta system whereas others were collected with a LiveAmp system, PSGpower has experimental support for processing these data files in a single batch. To try this, you need to create a comma separated value (.csv) file in your data directory called “PID_Condition_Montage_Key.csv” that defines the mapping of recordings to parameter types. The information in this file has to follow a specific format; for an example, see the “Example_PID_Condition_Montage_Key.csv” file distributed with PSGpower in the /documentation/ subdirectory. Whichever labels (e.g., “CHILD_LIVEAMP”, “EMBLETTA”) you apply to your recordings in the PID_Condition_Montage_Key.csv file, you can then refer to in your Preproc_Settings.txt file to engage in the appropriate preprocessing steps for each recording. The alternate approach is to run separate subbatches of your data comprised of only one set of recording parameters at a time (e.g., run a batch of all Embletta recordings, and another batch of all LiveAmp recordings).**

## Sleep stage notation software
After selecting your data directory, a new drop-down list will appear in the Step 1 panel allowing you to select which software you used for sleep stage notation. The options are SleepSMG/Hume, TWin, or RemLogic.

**NOTE: If different scoring software was used for different recordings in your dataset, you can use the "PID_Condition_Montage_Key.csv" described above to indicate this as well. See the “Example_PID_Condition_Montage_Key.csv” file distributed with PSGpower in the /documentation/ subdirectory for an example of how to use different scoring software for different recordings.**

**NOTE 2: The "None" option in this dropdown box was implemented for a specific use case in which a researcher had not yet staged a recording, but wanted to visualize and quantify a delta envelope for the recording without regard to stage time. While this is not the intended use of PSGpower, this option is maintained for others who might have the same desire.**

## EEG Sampling Frequency
Input the sampling rate of your EEG/PSG recordings when asked. If you are unsure of this, you can enter a wrong value here and PSGpower will detect that it is wrong during the common preprocessing, determine and report the correct sampling rate from the data, and exit so you can try again. 

After you have entered your sampling frequency, hit enter to proceed. This will cause the file list to appear in Step 1 (red arrow in Fig 5), and also reveal the Step 2 panel. 

![image](https://user-images.githubusercontent.com/6626048/171055395-e9b571fd-d713-4c49-9e5d-d8a564dad263.png)

_**Figure 5 - PSGpower GUI with fully populated Step 1**_

## Choose subset (optional)
After you have selected a data directory, the file list will show the EEG/PSG file filename for each participant that was detected in that directory. In some cases you may not want to process all the data files that were detected, such as if a particular participant had a false start recording (e.g., PSG103.vhdr), before their real session recording (e.g., PSG103_02.vhdr). In this case, you can click the “Choose Subset” button to select only whatever subset of the detected data that you DO want to process. 

After clicking “Choose Subset”, use the Ctrl and/or Shift keys to select whichever files you DO want to process in the file list, then click the “Update File List” button to confirm your choice (see Figs 6, 7). You can repeat this process as many times as desired. If you need to re-add data files after subsetting, you can start Step 1 over by clicking the “Add Directory for Analysis” button again.

![image](https://user-images.githubusercontent.com/6626048/171055441-2db3a5f9-70fa-4ad3-a6df-35530b44bbf7.png)

_**Figure 6 - Selecting a subset**_

![image](https://user-images.githubusercontent.com/6626048/171055465-764eb6f6-e3df-4ca3-926f-d22c58398b3b.png)

_**Figure 7 - After subset selection**_

# Step 2: Select signal processing approach
After providing basic details about your experiment and where to find your data in Step 1, the Step 2 panel will appear (Fig 8). The Step 2 panel allows you to choose one of the several analysis modules in PSGpower using the Analysis Method dropdown list (Fig 8, red arrow), and then set all of the parameters for that module in the tab that appears. The details of each Method, including the locations where output files are saved, are described below. 
 
![image](https://user-images.githubusercontent.com/6626048/171055490-dc794507-1e39-4867-ae2d-f13a46b34347.png)

_**Figure 8 - Step 2**_

When you choose a module from the drop-down list, it causes the module-specific Parameters tab to appear, along with the Step 3 (Initial frequency band) and Step 4 (Optional settings) panels. When you change your module selection in Step 2, it updates default settings in Steps 2 and 3.

![image](https://user-images.githubusercontent.com/6626048/171500056-37028f7b-5176-40c4-b95b-852f986c2397.png)

_**Figure 9 - Fully populated PSGpower window**_

## Hypnogram
The Hypnogram module generates a basic hypnogram for each participant, briefly displays it on the screen, and saves it to disk as a .png image. You can choose whether or not to also include a (fully redundant) ribbon plot of sleep stages above the hypnogram. The ribbon plot is a linear hypnogram where each stage is shown as a block of color (Wake/Other = white; NREM1 = cyan; NREM2 = grey; NREM3 = blue; REM = green).

### Output
The Hypnogram module saves each participant’s hypnogram as a separate .png file in ::YourDataDirectory::/EEG_GroupOutput/figs/Hypnogram.

![image](https://user-images.githubusercontent.com/6626048/171055560-683798b6-abc7-4e7e-a638-51384b90f3e2.png)

_**Figure 10 - Hypnogram module parameters tab**_

**NOTE: The Hypnogram module is a great place to start if you have any concerns regarding whether your sleep stage notation files were imported and processed correctly. The hypnogram created by this module reflects PSGpower’s internal representation of sleep staging and how it relates to EEG/PSG recording time, so if the output of the Hypnogram module matches what you see in your original scoring software you can feel confident that sleep staging information was imported and processed correctly. Conversely, if output from the Hypnogram module looks off or wrong in any way, or the time axis does not make sense or align with your scoring software, then something has gone wrong with your staging notation import and processing. If so, it is necessary to fix this issue before moving forward, as all processing methods rely on PSGpower’s internal representation of how sleep staging notation aligns with EEG/PSG recording time.**

![image](https://user-images.githubusercontent.com/6626048/171055579-f19a8212-00a1-484b-b54a-f4eb906a7457.png)

_**Figure 11 - Hypnogram module output example, including raster stage plot**_

## Spectra (EEGLAB)
PSGpower contains two different modules for visualizing the spectral amplitude of your recordings. The first of these modules is Spectra (EEGLAB), a simple frontend for EEGLAB’s [pop_spectopo](https://eeglab.org/tutorials/08_Plot_data/Plotting_Channel_Spectra_and_Maps.html) tool that creates a frequency-domain spectrum from time-domain EEG data. The advantages of using PSGpower for this (as opposed to just opening EEGLAB directly) are: (1) the Spectra modules in PSGpower respect your sleep stage choices indicated in Step 3, so you can easily calculate a spectrum for e.g. stages N2 and N3 only, and (2) PSGpower makes automated batch processing easier.

The “time interval for spectra” option allows you to choose a custom time range within your recording over which to calculate the spectrum, enabling you to do things like look at spectral amplitude only from the first two hours of the night, or the last hour. Importantly, time interval selection interacts with sleep stage selection in Step 3. This allows for simple, flexible calculation of frequency spectra for complex portions of the recording like “the first 60 minutes of N2 or N3 sleep”, or “the second 30 minutes of REM sleep”. Additionally, you can specify the x-axis (frequency) limits for the output plot, and you can opt to apply a 60 Hz notch filter (Parks-McClellan) to the recordings prior to generating the frequency spectra.

![image](https://user-images.githubusercontent.com/6626048/171055628-f54de468-bc81-4103-a0e1-00caed59338b.png)

_**Figure 12 - Spectra (EEGLAB) module parameters tab**_

### Averaging across channels
Shortly after you start the Spectra (EEGLAB) module, a dialog will appear asking which channels you want to calculate an average spectrum over. Choose the channels you want using this dialog, and continue. You only have to choose for the first participant, then that choice will be used for all participants. 

**Note: Spectra (EEGLAB) will average over the channel indices (e.g., [1, 3, 5, 6]) matching the channel names you choose here for all participants, which is not necessarily the same as channel names (e.g., [Fz, FC2, P6, P8]). So, if channel orders are not identical for all your participants (i.e., different recording montages or systems were used for different participants), you may accidentally average over different electrode combinations for different participants with this tool. In case it is not clear, this would be a catastrophic error that invalidates all downstream analyses, so be careful! Spectra (EEGLAB) has internal logic to check for and avoid this possibility, but it is not foolproof. It is therefore recommended to run participants that have different channel orders (or that were collected using different recording systems) as separate subgroup batches.**

### Averaging across participants
After all participants have been processed, a dialog will appear asking which participants to (grand) average over. If you would like a grand average spectrum plot, choose the desired participants here. Otherwise, choose “none”.

### Output
The Spectra (EEGLAB) module saves the spectra it generates for each participant (i.e., the actual numeric data) as *.mat files in ::YourDataDirectory::/Output/Spectra, and saves images of the spectra as *.png files (per-participant all channels, per-participant channel-averaged, and group-averaged) in ::YourDataDirectory::/EEG_GroupOutput/figs/Spectra. 

**Note: The output from EEGLAB’s ‘spectopo’ function (and therefore, from the Spectra (EEGLAB) module) is presented as log-transformed power spectral density, in units 10*log10(μV<sup>2</sup>/Hz). These units can also be considered decibels (dB). Power spectral density normalizes spectral power values by the frequency resolution of the spectrum, which is important for comparing across different datasets and analysis methods; for more discussion of the distinction between spectral power and power spectral density, see https://community.sw.siemens.com/s/article/what-is-a-power-spectral-density-psd.** 

![image](https://user-images.githubusercontent.com/6626048/171055660-7f2369d1-13be-4902-83da-4d654522cabf.png)

_**Figure 13 – All-channel spectrum for the first 30 min of N2/N3 sleep from one participant, with scalp amplitude maps every 2 Hz. Note the shift in spindle topography from frontal at 11 Hz (“slow spindles”) to central at 13 Hz (“fast spindles”). The messy topography in the delta band suggests artifacts in this frequency range, which is not uncommon.**_

![image](https://user-images.githubusercontent.com/6626048/171055673-3f99d8dd-2770-42e6-9230-6d79dfd7bc9c.png)

_**Figure 14 – Channel-aggregated spectrum for the same participant and sleep bout segment, showing the across-selected-channel mean (red), median (blue), and standard deviation (black). The list of channels aggregated across is shown in the figure title. Note the high delta power, and the sigma “bump”. Note also that the mean and median do not diverge substantially, suggesting that there are no outlier channels among those chosen for averaging. A large divergence between mean and median, especially if it is across all/most frequencies, would suggest one or more bad channels made it into the average.**_

## Spectra (FieldTrip):
The second PSGpower module for visualizing the spectral content of your data is Spectra (FieldTrip), a frontend for FieldTrip’s [ft_freqanalysis](https://www.fieldtriptoolbox.org/reference/ft_freqanalysis/) function. Spectra (FieldTrip) creates a spectrum using an overlapping-windowed FFT approach similar to [Welch’s method](https://en.wikipedia.org/wiki/Welch%27s_method), employing a single Hanning taper. For more info on how ft_freqanalysis works, see the tutorial at http://www.fieldtriptoolbox.org/workshop/madrid2019/tutorial_freq/.

The Spectra (FieldTrip) module also allows the statistical comparison of spectra from two groups using cluster-based permutation analyses (CBPA), as implemented in FieldTrip’s [ft_freqstatistics](https://www.fieldtriptoolbox.org/tutorial/cluster_permutation_freq/) function. For an overview of CBPA in FieldTrip, see the tutorial at https://www.fieldtriptoolbox.org/tutorial/cluster_permutation_freq/. For a published example of the CBPA output from the Spectra (FieldTrip) module, see the Supporting Information of ([Fitzroy, Kainec, & Spencer, 2021; Eur. J. Neuro](https://doi.org/10.1111/ejn.15468)).

Similar to the Spectra (EEGLAB) module, an advantage of using PSGpower (as opposed to FieldTrip directly) is that it respects your sleep stage choices from Step 3, making it easier to see spectral amplitude within only certain sleep stages. Additionally, because FieldTrip is a command-line driven interface, the GUI of PSGpower makes the ft_freqanalysis and ft_freqstatistics tools more accessible.

Similar to the Spectra (EEGLAB) module, for the Spectra (FieldTrip) module you can choose: a custom time range that respects sleep stage choices from Step 3 (allowing e.g. the first 30 min of combined N2/N3 sleep) to use when calculating the spectrum, the x-axis (frequency) limits for the plot, and whether or not to apply a 60 Hz notch filter before calculating the spectrum. Additionally, you can specify the width of the window to use, and the proportion that consecutive windows should overlap by. A good rule of thumb for windowed FFT methods is that your time window should allow at least three full cycles at the lowest frequency of interest; the default window length of 10 sec meets this criterion down to 0.3 Hz, ensuring that spectral amplitude in the lower end of the delta range is properly calculated. If you are interested in looking further down in the subdelta range, a wider window may be advisable.

![image](https://user-images.githubusercontent.com/6626048/171055706-e563a234-dbca-4cfd-8faa-ab03532af2d5.png)

_**Figure 15 – Spectra (FieldTrip) module parameters tab**_

### Averaging across channels
Shortly after you start the Spectra (FieldTrip) module, a dialog will appear asking which channels you want to calculate an average spectrum over. Choose the channels you want using this dialog, and continue. You only have to choose for the first participant, then that choice will be used for all participants. 

**Note: Spectra (FieldTrip) will average over the channel indices (e.g., [1, 3, 5, 6]) matching the channel names you choose here for all participants, which are not necessarily the same as channel names (e.g., [Fz, FC2, P6, P8]). So, if channel orders are not identical for all your participants (i.e., different recording montages or systems were used for different participants), you may accidentally average over different electrode combinations for different participants with this tool. In case it is not clear, this would be a catastrophic error that invalidates all downstream analyses, so be careful. Spectra (FieldTrip) has internal logic to check for and avoid this possibility, but it is not foolproof. It is therefore recommended to run participants that have different channel orders (or that were collected using different recording systems) as separate subgroup batches.**

### Averaging across participants 
After the initial individual participant spectra are calculated and saved, a dialog will appear asking you which participants you want to grand average over. You can perform as many group/subgroup grand averages as you like; to finish group average creation, choose 'none' in the participant selection dialog.

### Comparing participant groups
After stopping group average creation, you are given the option to run cluster-based permutation testing (in the frequency domain) between the last two groups you created. For an example of the output from this comparison, see the Supporting Information of ([Fitzroy, Kainec, & Spencer, 2021; Eur. J. Neuro](https://doi.org/10.1111/ejn.15468)).

### Output
Spectra (FieldTrip) saves the individual participant spectra it generates (the actual numeric data and associated details about their creation) as *.mat files in ::YourDataDirectory::/Output/FTspectra, and saves images of the spectra as *.png files in ::YourDataDirectory::/EEG_GroupOutput/figs/FTspectra. 

Additionally, for each group/subgroup identified, Spectra (FieldTrip) saves images aggregating and displaying the across-channel-averaged spectrum for each group/subgroup member, once with absolute power on the y-axis and again with log power spectral density on the y-axis, and an image aggregating and displaying the grand averaged spectrums for each group/subgroup processed so far in ::YourDataDirectory::/EEG_GroupOutput/figs/FTspectra. Spectra (FieldTrip) also saves into this directory a MATLAB workspace containing the configuration details of group comparisons, named ftsstats<date in YYYY-MM-DD>.mat.

![image](https://user-images.githubusercontent.com/6626048/171055816-9c7cd290-9b1f-4896-aa04-b1590ff39538.png)

_**Figure 16 – Spectra (FieldTrip) output for a single subject, showing all selected channels separately, along with the across-channel average (black). For comparison, this is the same subject illustrated for the Spectra (EEGLAB) method in the above section. Note the increased frequency resolution throughout for the FieldTrip method compared to the EEGLAB method, especially for the sigma bump, which now has a more clearly double-peaked structure (for slow and fast spindles).**_

## Power (Hilbert)
The Power (Hilbert) module extracts band-specific time-domain amplitude envelopes from your EEG data using the filter-Hilbert method, then performs channel-specific artifact detection and marking of the envelopes. For an introductory overview of the filter-Hilbert method, see the excellent “lecturelet” from Mike X. Cohen at https://mikexcohen.com/lecturelets/firfilter/firfilter.html. Mike’s videos are hands-down the best resource online for self-guided learning about EEG signal processing, and I would heartily recommend his videos on any topic you are interested in.

![image](https://user-images.githubusercontent.com/6626048/171055913-fce32808-666b-420d-87c9-1e02cd5c283f.png)

_**Figure 17 - Power (Hilbert) module parameters tab**_

The output of the filter-Hilbert method is conceptually similar to that of other methods for assessing amplitude within a given frequency band (e.g., generating an amplitude spectrum using Welch’s method and averaging the spectrum within the band of interest). However, the main advantages of the filter-Hilbert method are that 1) it fully preserves timing information, and 2) it allows tailoring filter charateristics to each band of interest. So, you can do things like excise certain time regions (e.g., N1 sleep, rolling eye movements) and concatenate the remaining EEG before averaging across time, in a manner that would cause problems for windowed FFT calculation (i.e., Welch’s method). Additionally, because filter-Hilbert creates an amplitude envelope across the entire sleep bout, it is helpful for analyzing the dynamics of sleep microstructure. 

**NOTE: For a published discussion of why our research group often uses the filter-Hilbert method for sleep PSG analyses (as opposed to more common methods like Welch’s), see the open peer review history (https://publons.com/publon/49465856/) for our manuscript “Ageing-related changes in nap neuroscillatory activity are mediated and moderated by grey matter volume”. Specifically, see the author response to the second minor point of Reviewer #2 (reproduced below in italics):**

_“Using the filter-Hilbert method to compute time-domain EEG amplitude within specified bands offers multiple advantages for our workflow compared to other methods of estimating EEG amplitude/power, e.g. the short-time Fourier transform method or similar time-windowed approaches. The primary advantage is that the filter-Hilbert method provides a full temporal resolution amplitude time series across the entire recording at each electrode. Starting from this full temporal resolution vector facilitates artifact excision from the amplitude time series in a manner more precise than is allowed by a temporally smeared time series of spectral amplitudes (e.g., from windowed FFT). Additionally, working with full temporal resolution amplitude envelopes also simplifies extracting temporal segments of sleep macrostructure, as there is no smearing over temporal boundaries as would be produced by a windowed FFT method. We apply this to separate out and concatenate temporal epochs of the first 60 min of N2/N3 sleep, which considers the temporal macrostructure of sleep EEG in a manner facilitated by the filter-Hilbert method._

_Ultimately, we posit that more common time-windowed spectral amplitude measures (e.g., short-time Fourier transform), and less common frequency-windowed temporal amplitude measures (e.g., filter-Hilbert), are equally valid for assessing EEG. However, we find that in practice the former favors frequency resolution and the latter favors temporal resolution. Though in the current manuscript we do ultimately collapse over the temporal microstructure of the EEG data for statistical analyses, working with a fully temporally precise representation of the data during intermediate pre-processing steps facilitates our workflow, while still providing a sufficient level of frequency resolution via band-optimized filter designs. We have added a brief description of this reasoning to Section 2.4.3 (first paragraph [pg. 14]).“_

![image](https://user-images.githubusercontent.com/6626048/171055935-7d8bb363-8bfe-4b35-b07c-6391c4333bed.png)

_**Figure 18 – GUI Step 3**_

The Power (Hilbert) module determines which frequency bands to extract amplitude envelopes for based on your input in Step 3 of the PSGpower GUI, shown in Figure 18. For each frequency band you can use the default recommended frequency boundaries, or supply your own. You likely should supply your own if working with developmental or special populations, or if you are following up on research from another lab that uses specific frequency ranges. The ranges supplied as defaults are a rough consensus in the sleep field for adults, but boundaries of these ranges do differ from group to group. Note that an exception is “subdelta”, which is not commonly considered in the sleep field, at least with that name; sometimes activity in this range is referred to as the slow oscillation (SO) or even cyclic alternating pattern (CAP).

You can use Step 3 to specify custom μV thresholds over which to detect and mark artifacts using EEGLAB’s Extreme Value Detection tool. Any sections of a channel’s recording with absolute value exceeding the μV threshold supplied here after bandpass filtering will be considered artifact, and marked as such. Note however that these artifactual regions are NOT excised from the recordings at this step.

You can also use the Sleep Stage checkboxes in Step 3 to extract an envelope over only certain sleep stages. However, it is generally advised to include all sleep stages when running Power (Hilbert), regardless of what sleep-stage-specific hypotheses you may have. This is because the amplitude envelopes generated by Power (Hilbert) are not quantified for statistical analyses until you run the separate Envelope Viewer module, in which you can also specify certain sleep stage combinations to measure. By including all sleep stages when running Power (Hilbert), the more time-consuming computational step, you can then run Envelope Viewer multiple times to ask different sleep stage questions (e.g., how does N2/N3 combined compare to just N3) without having to re-run the Power (Hilbert) module each time.

Additionally, there are parameter options in the Power (Hilbert) tab in the PSGpower_GUI (Figure 17), described below.

### Generate or load envelopes
You can choose whether to generate new envelope files or load existing envelopes. The general use of this module is to generate new envelopes each time, but if you need to regenerate the “*envelq*.mat” simple measurement output file for some reason you could load existing envelopes to recreate that output file using this setting.

### Filter order
You can choose whether to use PSGpower's hardcoded finite impulse response (FIR) filter order default of 164 for the theta, alpha, and sigma frequency bands, or to use Mike X. Cohen’s general rule of thumb for filter order for a given frequency band, which is (order = 3 * (sampling rate / minimum frequency)). The beta and low gamma bands are hardcoded to always use an FIR filter with order determined by Cohen’s rule of thumb, and the subdelta, delta, “sleep”, and “full“ bands are hardcoded to always use a 2nd order Butterworth infinite impulse response (IIR) filter.

### Artifact handling
Power (Hilbert) automatically detects and marks artifacts prior to envelope extraction using extreme value criteria that were titrated over multiple young adult sleep EEG datasets, and can excise these artifacts prior to calculating statistics in the Envelope Viewer module if requested. Additionally, individualized artifact handling can be performed by including experiment-specific or participant-specific data cleaning code in your custom Preprocessing_Settings.txt file. As a reminder, the Preprocessing Settings file can contain any EEGLAB, ERPLAB, or base MATLAB code that you wish to use, so the EEGLAB and ERPLAB artifact tutorial pages could give useful guidance on what tools you might want to apply here.

You can also choose whether to apply a 10 Hz lowpass filter to the amplitude envelopes after they are generated. This was an approach to smoothing/reducing artifacts implemented in the early days of PSGpower, but it does distort the data so it is generally not recommended for use. The better approach is to perform any necessary individualized data cleaning steps prior to extracting the amplitude envelopes. 

### Theta filter design
Our research group has experimented with several different theta filtering approaches to balance heavily reducing the huge spectrally adjacent delta amplitude with not accidentally reducing the theta signal. The final recommended approach (titrated based on young and older adult nap sleep data) is a Chebyshev type II filter requiring ≥ 20 dB attenuation in the stopband (minimum frequency to 1 Hz higher than the maximum frequency specified for theta in Step 3) and ≤ 2 dB attenuation in the passband (0.5 Hz higher than the minimum frequency to the maximum frequency specified for theta in Step 3). This filter is referred to as ‘cheby2’ in the PSGpower GUI. There are also legacy options for ‘cheby1’ (a Chebyshev type I filter: this will suppress the stopband [i.e., delta] even harder, but at the expense of passband ripple), and ‘fir’ (164th order FIR filter. Same as what is used for sigma, but not very effective at isolating theta in our experience).

This is extremely conceptually important for sleep EEG data, as suboptimal theta filtering characteristics will allow the delta signal to leak into your theta measures, artificially making theta appear to act as “delta Jr.” in your analyses. In fact, theta is often not examined in NREM sleep in the literature, and when it is it is often heavily correlated with delta; it is possible that this correlation reflects poor theta isolation due to suboptimal filter choices. For what it’s worth, our optimized theta filtering approach revealed novel and robust findings relating NREM theta to memory consolidation in the one manuscript in which we have applied it ([Fitzroy, Kainec, Seo, & Spencer (2021a) _Neurobiol Learn Mem_](https://doi.org/10.1016/j.nlm.2021.107508)), which is a fairly uncommon finding.

### Output
The primary outputs of the Power (Hilbert) module are band-specific, filtered, envelope-extracted transformations of your original PSG recording, in EEGLAB format (.set/.fdt pairs). These transformations are saved in ::YourDataDirectory::/SETs/. Information about each transformation is stored in the filename, in the format [PID]_[referencestatus]_[band].set. For example, extracting delta and sigma envelopes for participant PSG101 generates the following transformation files: 

PSG101_reref_delta.set

PSG101_reref_delta.fdt

PSG101_reref_sigma.set

PSG101_reref_sigma.fdt

Each of these transformation files is effectively a copy of your original recording and will have the same file size, which can add up quickly if you have limited storage space (e.g., you are on a network share), so keep that in mind when choosing where to place your data when running Power (Hilbert).

Power (Hilbert) also saves rudimentary measurements of the extracted envelopes as .mat files in ::YourDataDirectory::/Output/envelope_NoLP (or envelope_LP if you apply a lowpass filter to the envelopes). Each of these files contains a structure called ‘envelq’, which includes the participant ID, and for each channel, the channel label, the sum of the non-artifactual sections of the rectified (i.e., absolute value) envelope for that channel (‘rectint’ field), the total number of samples in the recording (‘totalpnts’ field), the total number of non-artifact samples in the recording (‘cleanpnts’ field), and the “amplitude density” of the envelope (rectint / cleanpnts; ‘normrectint’ field).

Though the rudimentary measures provided in the .mat files generated by Power (Hilbert) can be useful, for more flexible consideration of the envelopes, including the ability to visualize them for quality control and take multiple different types of measures, it is recommended to run the Envelope Viewer module after running Power (Hilbert).

## Power (newtimef)
The Power (newtimef) module uses EEGLAB’s ‘newtimef’ function to generate 2-dimensional time-frequency representations (TFRs) of the 1-dimensional EEG waveforms in your sleep recordings. The resulting TFRs, which can also be called neural spectrograms, are similar in appearance and concept to the multitaper spectrograms most prominently used for sleep EEG by the Prerau group (see https://prerau.bwh.harvard.edu/ for publications and tutorials). If you have ever worked with auditory spectrograms the concept is identical; in both cases you end up with a 2D image showing power as pixel color or intensity along the grid of time on the x-axis and frequency on the y-axis. This structure can highlight the dynamics of frequency specific activity, such as a relative dominance of spindle/sigma activity vs. that of delta activity. For sleep EEG, this drastically improves the “glanceability” of sleep macrostructure.

The difference between the TFRs generated by Prerau et al. and those generated by PSGpower are the spectral decomposition technique. Prerau et al. use a multitaper technique based on discrete prolate spheroidal sequences (DPSS), whereas PSGpower uses EEGLAB’s wavelet-based method for spectral decomposition. The difference in output is more of inches than of feet, although searching the web for ‘dpss vs. wavelet’ or ‘multitaper vs. wavelet’ will demonstrate that some researchers have very strong feelings about those inches.

![image](https://user-images.githubusercontent.com/6626048/171056000-c4d7212f-444c-4185-8680-ec3c65ef718c.png)

_**Figure 19 - Power (newtimef) module parameters tab**_

Shortly after you start the Power (newtimef) module, a dialog will appear asking which channels you want to calculate TFRs for. Choose the channels you want using this dialog, and continue. You only have to choose for the first participant, then that choice will be used for all participants. 

A PSGpower module for the across-participant comparison of TFRs generated by Power (newtimef) is in development and functional for our research group's internal use. If you would like to use this in-development code before it is publicly released, please contact ahren.fitzroy@gmail.com.

### Output
Power (newtimef) saves the TFRs generated for each electrode, frequency band, and participant as *.mat files in ::YourDataDirectory::/Output/newtimef_<#frequencies>freqs/band_<currentband>/<PID>/, and as double-precision *.tif images in ::YourDataDirectory::/Output/newtimef_<#frequencies>freqs/band_<currentband>/TIFFs/.

## Spindle Detection (Ferrarelli)
The Spindle Detection (Ferrarelli) module automatically detects sleep spindles in your recordings, using an algorithm originally described in [Ferrarelli et al., 2007 _J Am Psychiatry_](https://doi.org/10.1176/ajp.2007.164.3.483). The initial codebase for this module was provided to the Somneuro Lab in 2016 by the Sleep and Development Lab at CU Boulder.

![image](https://user-images.githubusercontent.com/6626048/171056045-db72111b-5be7-4607-a8bf-6479a44674fe.png)

_**Figure 20 - Spindle Detection (Ferrarelli) module parameters tab**_

### Algorithm overview
At a high level, the Spindle Detection (Ferrarelli) module performs the following steps for each channel in your recordings:

1)  Bandpass filter the data to the sigma band, defined as 11 - 15 Hz per Ferrarelli’s original implementation, using a Chebyshev Type II filter. The Chebyshev Type II filter is defined with passband boundaries [11 15], and stopband boundaries [10 16]. In other words, 10-11 Hz and 15-16 Hz are rolloff regions of the filter, within which amplitude is decreased but not reduced to zero. 

2) Rectify the filtered data. I.e., take the absolute value of each sample of the filtered signal, converting the signal to magnitude without regard to electrical polarity (positive/negative).

3) Create a peak index “envelope” of the rectified filtered channel signal by identifying peaks (zero-crossings of the channel derivative). Note that the resulting “envelope” is not a true envelope of the type generated by the Power (Hilbert) module, but rather a concatenation of amplitude peaks not in the original time domain of the channel recording.

4) Identify spindle peaks in NREM2+ sleep using the thresholds specified in the GUI. If requested, plot the results of the spindle detection for the current channel as a Figure (see Figs 21, 22).

5) For each spindle peak that also has an identifiable onset and offset, take several measurements (onset time, offset time, peak amplitude, peak time, amplitude slope from onset to peak [μV/sec], frequency, integrated amplitude, 30s epoch, 6s epoch, sleep stage containing the spindle), store these measures in a structure named Spindles. After spindles have been detected and quantified in all channels, the Spindles structure containing measures from all channels is saved as a .mat file in ::DataDir::/Output/bldr_spindles. 

![image](https://user-images.githubusercontent.com/6626048/171056076-4afab8f1-0009-4d70-961f-a2d9c07893ee.png)

_**Figure 21 – Example Ferrarelli visualization. Participant ID and current channel label are shown in the plot title. The grey trace is the full original channel recording, the dark blue trace is NREM2+ samples only of this recording. The bandpass filtered signal is plotted in green, with the rectified version overlaid in dotted black; these traces are not visible at this level of zoom however, because they are both obscured by the markers indicating the peak index “Envelope” (red), the peaks of the peak index “Envelope” (black), the troughs of the peak index “Envelope” (cyan), and identified spindle peaks (black squares). For a zoomed-in view of the rectified filtered signal showing these markers in more detail, see Figure 22.**_

![image](https://user-images.githubusercontent.com/6626048/171056100-3bde26b6-f3d5-4b65-8e16-27f4a8f718df.png)

_**Figure 22 - Sample zoomed-in section of the filtered (green) and rectified (dotted black) traces from the Ferrarelli visualization shown in Figure 21. Markers show the peak index “Envelope” (red), the peaks of the peak index “Envelope” (black), the troughs of the peak index “Envelope” (cyan), and identified spindle peaks (black squares).**_

### Run-time options
Like other PSGpower modules, Spindle Detection (Ferrarelli) allows you to set run-time options using the GUI tab in Step 2. 

### Thresholds
The most algorithmically consequential run-time settings are the Lower and Upper thresholds. These parameters are channel-mean-relative thresholds for detecting spindle peaks (Upper Threshold; UT) and onsets/offsets (Lower Threshold; LT). Using detection thresholds that are proportional to the channel mean helps the algorithm work similarly across individuals. Proportional thresholds also theoretically help the algorithm work similarly well across different electrode locations, despite the known scalp topography differences of sleep spindles (e.g., Fitzroy et al., 2021 _Eur J Neuro_).

The Upper Threshold is the value (in number of times the channel mean) that the bandpass-filtered and rectified channel amplitude needs to increase above for a spindle peak to be detected. In other words, a UT setting of 8 means that any spikes in channel amplitude larger than 8 times the mean of that channel will be identified as a spindle peak. 

The Lower Threshold is the value (in number of times the channel mean) that the bandpass-filtered and rectified channel amplitude must fall below before and after the detection of a spindle peak to mark the onset and offset of that spindle. So, an LT setting of 2 means that for each detected spindle peak, the first preceding and following times at which the channel amplitude decreases to less than two times the mean of the total channel will be identified as the spindle onset and offset, respectively.

### Resample to 128 Hz?
You can use this checkbox to indicate whether or not to resample your data to 128 Hz prior to filtering. The original script provided to the Somneuro Lab by the CU Boulder Sleep and Development Lab always resampled to 128 Hz for compatibility with the filter design. Ahren at SNL modified the filter design to work across data with different sampling rates, so this resampling step should no longer be necessary, but can be invoked for compatibility with CU Boulder if desired.

### Draw stages of waveform?
You can use this checkbox to indicate whether or not to plot visualizations of the spindle detection process for each channel as it is processed (e.g., Figs 21, 22), which can be very helpful for assessing the autodetection quality. This is always a smart step for quality control. Depending on how many channels and participants you are running however, you may want to turn these visualizations off when performing batch processing. The images wait for 3 seconds each before moving on to the next one, so they do not require input for your batch process to continue, but if you do not disable plotting you may find several hundred plots when your batch script is complete if you are using high-density data. 

### Lowpass sigma “Envelope”?
You can use this checkbox to indicate whether or not to perform a 2 Hz low-pass filter on the peak index “Envelope” created by the algorithm before detecting spindle peaks. This is not generally recommended, but was implemented to reduce the multicounting of single spindle events in one pilot developmental dataset, and may be useful in other limited circumstances. 

**Note: The reason this option is not generally recommended is that applying a filter to the peak index "Envelope" assumes that the "Envelope" is an evenly-sampled time series, which it is not. The “Envelope” is better described as a vector of autodetected peaks in the filtered and rectified signal, and it is therefore not in the same time domain as the original filtered and rectified EEG signal, and not evenly-sampled. However, because the narrowly bandpassed data have approximately regular peaks, in practice this issue does not necessarily destroy the data. Use with caution though, or preferably, not at all.**

### Statistical output
The timing and other measured characteristics of the spindles autodetected using the Ferrarelli algorithm are collected across all channels in a structure called Spindles, which is saved to ::YourDataDirectory::/Output/bldr_spindles/ using the filename format [EEG filename]_Spindles.mat. One _Spindles.mat file is saved for each participant. The Spindles structure saved in this .mat file contains the following variables/measures:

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

#### SpindleOnsetViewer.m
This script allows you to view the onsets of the Ferrarelli-autodetected spindles overlaid over the original EEG file, using EEGLAB’s waveform viewer tool (eegplot). You can choose which electrode’s autodetection to view.

#### Spindle_Remover.m
This script can help you remove spindles from the saved output by their ordinal positions. So, if you have viewed the output of Spindle Detection (Ferrarelli) for a given participant recording and decided that the 4th, 32nd, and 51st spindles that were detected are actually not spindles (but were instead, e.g., spike artifacts), you can change the definition of the vector ‘kill’ in this script to: kill = [4, 32, 51]. To run this script, first load the appropriate _Spindles.mat file into the MATLAB workspace (you can drag and drop the .mat file directly into the Workspace panel of MATLAB), then edit the kill vector manually in the script, then run the script. The output of this script is a .csv file reporting the onset times, offset times, frequencies, and peak amplitudes for each spindle that you did not delete. This output .csv file is saved in the current MATLAB directory with the naming convention {PID]_[channel]_Spindles.csv. 

**NOTE: This script does not adjust the density output measure to reflect the reduced number of spindles. But, given that it does not save a new _Spindles.mat file, and rather creates a new .csv output file with a limited number of dependent variables, this does not create errors.**

#### PSGpower_bldrcollate.m
This script aggregates spindle measures across spindles within each channel, and saves the output to a .csv file suitable for basic statistical analyses. For each channel, spindle count and density are collated with the across-spindle means and standard deviations for spindle peak amplitude (maxAmp), frequency, normalized integrated amplitude (ISAs), and duration. The output is saved as a .csv file starting with ‘AutoSpindle_’.

## Envelope Viewer
The Envelope Viewer module visualizes and quantifies amplitude or power envelopes previously created using the Power (Hilbert) module. Because Power (Hilbert) is computationally expensive and can take a long time to run, having Envelope Viewer as a separate module allows you to test multiple hypotheses using your envelope data more efficiently, without having to re-extract envelopes each time.

The Envelope Viewer tab is dynamic, hiding and showing different options as certain choices are made. Figure 23 shows the full panel with all options visible; at any given time you will only see a subset of these options.

![image](https://user-images.githubusercontent.com/6626048/171056158-a497e5c8-deca-4db4-b622-840552b2e019.png)

_**Figure 23 - Envelope Viewer module parameters tab (all options visible)**_

### Averaging mode
Envelope Viewer has two very different modes for viewing and quantifying the envelopes output by Power (Hilbert). You can either: 1) average across all (or a subset) of the electrodes in the recording to create a single time-domain envelope waveform per participant/condition (average across ‘chans’; Figure 24), or 2) average across all (or a subset) of the time in the recording to create a single envelope scalp map per participant/condition (average across ‘time’; Figure 25). These options can be selected between using the radio button titled “Average envelopes across:”.

If you choose to average across channels, after clicking the Analyze button a pop-up menu will allow you to select which channels to average across. If you choose to average across time, you can input a time interval to average across in the GUI boxes labeled “What time interval...” (or enter 999 in either input box to average across the entire recording). Importantly, the time interval selection specified in the Envelope Viewer GUI tab comes AFTER any changes to sleep stages requested in Step 3. This means that by using these options in combination, you can quantify your envelopes in complex ways like “mean delta amplitude in the first 60 minutes of N2 or N3 sleep”, or “mean theta amplitude in the second 30 minutes of REM sleep”.

**NOTE: The Envelope Viewer module defines chronological time as “hours since sleep onset” for viewing and quantifying envelopes, rather than as “hours since recording start”. Sleep onset is defined as the first of these two occurrences: 1) onset of the first N2/N3/REM epoch in the recording, or 2) onset of the first N1 epoch that is followed by another sleep stage without intervening wake. So, if the stage sequence is W-N1-N1-N1-N2, sleep onset would be epoch 2, but if it were W-N1-N1-W-N1-N2, sleep onset would be epoch 5.**

![image](https://user-images.githubusercontent.com/6626048/171056186-6528ff79-74c2-4731-a368-6f27552f88b3.png)

Figure 24 – Example channel-averaged delta amplitude envelope. In this example, the envelope was averaged across 12 frontocentral channels (FC1, FC2, F7, F8, F3, F4, CP5, CP6, C3, C4, CP1, CP2). Envelope Viewer includes a raster hypnogram above each channel-averaged envelope for convenience: N1 = cyan, N2 = grey, N3 = blue, REM = green, Wake = white.

![image](https://user-images.githubusercontent.com/6626048/171056203-b54da21a-6314-4412-83ee-3151a09a1867.png)

Figure 25 – Example time-averaged delta amplitude envelope, for the same participant shown in Figure 16. In this example, the envelope was averaged across the first 60 minutes of N2 or N3 sleep in the recording.

### Artifact options
In the Envelope Viewer GUI tab, you can choose between removing your marked artifacts entirely (RECOMMENDED), or attempting to "correct" them through smoothing, filtering, and/or baselining (MAY BE USEFUL IN LIMITED CIRCUMSTANCES). 

To exclude regions marked as artifact by Power (Hilbert) during envelope visualization and statistic extraction, check the box labeled “Mark artifactual samples as NaN?”. _**THIS IS THE RECOMMENDED WAY TO HANDLE ENVELOPE ARTIFACTS.**_ This option sets all artifact regions to NaN (Not a Number), effectively blanking that section of the envelope. The NaN sections show up as blank sections in the viewed envelopes, so the chronological time axis of the sleep bout remains intact. However, the NaN regions will be ignored by the various methods of quantification employed by Envelope Viewer.

Alternatively, you can choose to apply either a moving-windowed median smoother (‘smoothed’) or low-cutoff lowpass filter (‘lowlp’) to your envelopes. These options can be selected from the drop-down list titled “What artifact handling method should be used?”, and may be helpful if you have a lot of spike artifacts in your envelopes (e.g., the spikes evident at ~1.75 and ~6.2 hours in Figure 24). The median smoother replaces each sample of the envelope with the median of a surrounding temporal window of user-specified length; because the windows for adjacent samples overlap, this gives the envelope a nice smoothed appearance. 

**PROGRAMMING NOTE: There is a hidden case in the code for this switch named ‘stdev’, which sets any regions greater than 20 SDs beyond the envelope mean to NaN. This option may be elevated to the GUI in future updates, but can be enabled in code by a user if desired.**

The median smoother is also useful for viewing macro-level characteristics of the envelopes, by smoothing over a broad window (e.g., 90 sec). For example, compare Figures XX and YY; in Figure YY the ramping of delta into each N3 bout is more clear.

![image](https://user-images.githubusercontent.com/6626048/171056224-3850cd2b-c8f4-4b27-b787-2251385f2354.png)

Figure 26 – Example channel-averaged envelope for the same participant and 12 channels illustrated in Figure 24, but with 90-second-window median smoother ('smoothed' option) applied.

![image](https://user-images.githubusercontent.com/6626048/171056246-2d469f0d-6bae-426a-a05d-fa6bd5a6cf61.png)

Figure 27 – Example channel-averaged envelope for the same participant and 12 channels illustrated in Figure 24, but with low-cutoff lowpass filter ('lowlp' option) applied.

Under certain rare circumstances, you may want to apply a global baseline to your envelopes (i.e., subtract the envelope mean from each sample), or a local baseline in a moving-window fashion (i.e., subtract the current window mean from each sample in the window). These baselining approaches may be helpful if you have an artifactually high noise floor in your envelopes (the envelopes appear to be floating above the x-axis), or if you are interested in temporally local changes in the amplitude envelope. To apply either of these baseline options, check the appropriate box in the Envelope Viewer GUI tab. If you opt to apply a local baseline, you can also set the length of the moving window in the GUI. 

**NOTE: The global and local baseline options DEFINITELY distort the data, and should not be used unless you understand how they distort your data and what the ramifications are for interpretation!**

### Other options
In addition to the averaging and artifact handling options, there are some basic Envelope Viewer settings selectable in the GUI tab. 

#### Theta Filter Mode
If working with theta envelopes you can use the Theta Filter Mode dropdown list to choose which filtered envelopes to load (FIR, cheby1, cheby2, none). The choice you make here determines which envelopes are loaded from disk, so if Power (Hilbert) has run multiple times and created theta envelopes using different filter options, make sure to take care when choosing what to load in Envelope Viewer. 

#### Collate or load envelopes?
This radio button specifies whether new within-participant-averaged envelopes should be created using the current GUI settings and collated across participants, or a file containing previously averaged and collated envelopes should be loaded. If you choose to load a previously collated envelopes file, GUI prompts will appear after you click the Analyze button asking which file (and which of the bands contained within the file) to load. The main use of this is to save time by reloading envelopes that you previously quantified by sleep stage to quantify again by hour of the recording, or vice-versa. Otherwise it would be recommended to collate a new averaged envelopes file each time you run Envelope Viewer.

#### What envelope type?
This radio button selects between plotting and quantifying amplitude envelopes (which are the output of Power (Hilbert)), or first converting to power envelopes. Power simply equals amplitude squared, so power envelopes are generally larger and have accentuated peaks relative to amplitude envelopes (compare Figures XX/YY). Note that power envelope peaks will be accentuated whether they are signal or noise, so consider that in your choice and interpretation- and always view your data to evaluate your choices.

![image](https://user-images.githubusercontent.com/6626048/171056278-f7b4e200-bd0d-4cf0-ad69-1539a25f67b5.png)

Figure 28 – Example channel-averaged power envelope for the same participant and 12 channels used for the amplitude envelope illustrated in Figure 24.

#### Quantify envelopes
This radio button selects whether the statistical output saved by Envelope Viewer quantifies the envelopes separately by hour (e.g., Hour 1 amplitude, Hour 2 amplitude, Hour 3 amplitude…) or separately by stage (e.g., N1 amplitude, N2 amplitude, N3 amplitude…).

#### Omit empty plots
If you have participants with missing conditions or otherwise empty data, you can check this checkbox to not plot or quantify those participants. Note: this option has been buggy from the start, and despite my repeated efforts to fix it, it always seems to find some new way to break. So, probably better to avoid using it.

### Running Envelope Viewer
When you start the Envelope Viewer module by clicking the Analyze button in the GUI, it first asks if you want to add a suffix (e.g. “_proc1”, “_proc2”, “_smoothed”) to the output envelope filenames. This is very useful for saving and distinguishing multiple batches run on the same day, as the default option adds only today’s date to the filename and will overwrite other files in the same folder with the same name.

Envelope Viewer then pops up a series of dialogs to determine the rest of the viewing and statistical options. These dialogs differ depending on whether you are creating channel-averaged (waveform) or time-averaged (scalp map) envelopes.

#### Running Envelope Viewer in channel-averaged envelope (i.e., waveform) mode

1) A dialog appears to select which channels to average, view, and quantify. 

**NOTE: The channel indices != channel names issue described for other channel chooser dialogs should not apply here, because for each participant channel numbers are identified by searching the list of channels for the channels requested in the first participant. This could create silent errors though if some of the channels are labelled differently- for all participants other than the first, the across-channel average will contain only the channels that have labels selected in the dialog box for the first participant. In other words, if you request [FCz, Cz, P1, P2] in the first subject, and Cz is named “CZ-REF” in the second subject, the second subject average will contain only [FCz, P1, P2]. Note also that as of 2022-03-07, the actual electrodes used for each participant are output to the command line and therefore stored in the saved penviewer diary log. Prior to 2022-03-07 this output was the intended channels, not the actual per participant channels, so unfortunately previous logs can’t be trusted.**

2) If loading previously collated envelopes a pop-up dialog asks which bands should be loaded from the requested file.

3) Interactive plots of the channel-averaged envelope for each participant are plotted. In the interactive plots you can click on each individual envelope to zoom in, and then again to zoom back out.

4) Statistics are measured and written out to disk. Channel-averaged envelope statistics are calculated either for each sleep stage (ByStage) or for each hour of the recording (ByHour), depending on which option was selected in the GUI.

##### Statistics by sleep stage option (ByStage)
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

##### Statistics by hour of the recording option (ByHour)
The ByHour statistical output option creates separate .csv files for each combination of frequency band and measure (mean, Int, NormInt), as well as .csv files reporting minutes spent in each sleep stage. These .csv files all report measures separately within each hour of the recording. (NOTE: This is functional for recordings up to 24 hours long. If you have somehow managed to load a 24+ hour plus recording into MATLAB, I will assume you have the technical ability to modify this code to work with your data. – ABF)

The statistics output by the ByHour option are as follows:

Ints = The sum of all non-artifact envelope samples within each hour of the recording.
MATLAB code: outints{b}{f,s} = sum(curhourdata, 'omitnan');

NormInts = A time-normalized version of the “Ints” measure, which has been divided by the cumulative length (in seconds) of non-artifact envelope in each hour. In other words, the average sum of the non-artifact portions of the envelope per second for each hour. This could alternately be described as amplitude (or power) density.
MATLAB code: outnormints{b}{f,s} = outints{b}{f,s} / (length(curhourdata(~isnan(curhourdata)))/srate);

Means = The mean of all non-artifact envelope samples within each hour of the recording.
MATLAB code: outmeans{b}{f,s} = nanmean(curhourdata);

#### Running Envelope Viewer in time-averaged envelope (i.e., scalp map) mode

1) A dialog will appear asking which one (or more) collated envelope files to load. You will be asked this even if you chose to create new collated files; to use your newly created file for statistics, just look for today’s date in the filename or ‘Date modified’ field. If more than one file is loaded, they can be compared using cluster-based permutation analyses (CBPA). If only one collated envelope file is chosen, a secondary dialog will ask whether you want to perform CBPA on two subcohorts within the one collated envelope file, or to not perform CBPA at all.

2) A dialog will ask whether or not to analyze topographically relative envelopes by dividing across all channels. Answering no will continue to use “absolute” (i.e., not topographically normalized) envelopes. See (e.g.) [Fitzroy et al., 2021 _Eur J Neuro_](https://doi.org/10.1111/ejn.15468) for details of the absolute vs. relative amplitudes produced by this module.

3) A dialog will ask which channels to include in scalp maps.

4) A dialog will next ask you to locate the appropriate channel locations (.ced) file for your data. If you do not have a .ced file, you can autodetect channel locations based on channel names by closing this dialog without selecting any files.

5) A dialog will ask which bands to load for the current collated file. If performing CBPA on subcohorts in the same collated file, this dialog will identify the current subcohort. If theta is among the loaded bands, you will also be asked which filtering approach to load for theta. Cancel the dialog to select ‘none’ as a hidden option. (Programmer’s note: I should carry this setting over from the previous script instead.)

NOTE: The following steps ([BANDLOOP] through [/BANDLOOP]) are performed once for each frequency band being analyzed.

> [BANDLOOP]

> 6) A dialog will ask for a short name (e.g., “OA”, “YA”, “all”) to identify the first “group”. “Group” can mean the first of two collated files, the first of two subcohorts in a single collated file (if subCBPA was chosen), or the only cohort in a single collated file (if noCBPA was chosen). Do not include a leading underscore in your group name, as the module prepends one later when appropriate.

> 7) A dialog will next ask you to identify which participants from the first collated file are members of the first group.

> 8) Dialogs will next ask which frontal and occipital electrodes should be used to calculate the frontal/occipital (F/O) ratio (e.g., [LeBourgeois et al., 2019 _NeuroImage_](https://doi.org/10.1016/j.neuroimage.2019.05.072)).

> 9) Plots are generated of the time-averaged envelope (i.e., scalp map) for each participant, and the grand averaged time-averaged envelope for the first group. The individual scalp map plots are interactive; clicking on a scalp map will zoom in, then clicking again will zoom back out. NOTE: Scalp map clicking can be a little finicky due to how many layers topoplot plots. If you are having trouble getting the zoom to activate, try clicking in the ~Fz region of the scalp.

> 10) The time-averaged envelope (scalp map) data for each participant in the current frequency band are silently saved to disk in Fieldtrip’s ‘timelock’ data format, which can be directly imported into Brainstorm for later source estimation if desired. These files are saved to ::DataDir::/EEG_GroupOutput/envelope/topomaps. (Programmer’s note: These output files have two timepoints of data defined in them, which both contain the same averaged scalp map. This is a cheap hack to allow importing into Brainstorm, which refuses to load a Fieldtrip ‘timelock’ format datafile with a single timepoint.)

> The grand average scalp map plot is saved to disk as both .fig and .png, in a subfolder of ::DataDir::/EEG_GroupOutput/envelope/ with an autogenerated name based on the collated file name (e.g., “figs_[CollatedFileName”). (Programmer’s note: Why isn’t the grid of ISAs saved as a figure? That would probably be useful for most…)

> [/BANDLOOP]

11) If two collated envelope files were loaded, or if subCBPA was selected after loading one collated envelope file, steps 5 – 10 are then repeated for the second collated file or subcohort.

12) F/O ratio measures are saved to disk in ::DataDir::/EEG_GroupOutput/FOratio/ as a single .mat file with naming convention “FOratios_[Yes/No]SpatNorm_[DATE].csv”. This .mat file holds the ‘foratios’ structure, which contains the average amplitude in the F and O regions, and the F/O quotient, for all collated files, all frequency bands, and all participants in the current processing batch. These measures are also formatted into a .csv file saved in the same location, with an identical name.

NOTE: The following steps ([BANDLOOP2] through [/BANDLOOP2]) are performed once for each frequency band being analyzed.

> [BANDLOOP2]

> 13) As a quick statistical sanity check, scalp maps are first created and plotted of the t and p values from separate unpaired two sample t-tests at each electrode. The t map is thresholded at p < 0.01.

> 14) The two groups (or subgroups) are compared using cluster-based permutation analysis (CBPA) over channels as implemented in the Fieldtrip function ‘ft_freqstatistics’. This CBPA uses a Monte Carlo method with 1000 iterations, a cluster-level alpha of 0.05, and a permutation-test-level alpha of 0.025 (reflecting the two-tailed nature of the underlying independent-samples t-tests). For a more detailed description of this CBPA, see Method Section 2.4.4 of [Fitzroy et al., 2021 _Eur J Neuro_](https://doi.org/10.1111/ejn.15468). 

> The specific CBPA configuration settings sent to ft_freqstatistics are as follows (see https://www.fieldtriptoolbox.org/reference/ft_freqstatistics/ for detailed explanation of these parameters): 

> cfg = [];
> cfg.method = 'montecarlo';
> cfg.statistic = 'ft_statfun_indepsamplesT';
> cfg.correctm = 'cluster';
> cfg.clusteralpha = 0.05;
> cfg.clusterstatistic = 'maxsum';
> cfg.minnbchan = 2;
> cfg.neighbours = neighbours; %Defined earlier via triangulation
> cfg.tail = 0;
> cfg.clustertail = 0;
> cfg.alpha = 0.025;
> cfg.numrandomization = 1000;
> cfg.ivar = 1;
>             
> design = zeros(1,size(ftg1.powspctrm,1)+size(ftg2.powspctrm,1));
> design(1,1:size(ftg1.powspctrm,1)) = 1;
> design(1,(size(ftg1.powspctrm,1)+1):(size(ftg1.powspctrm,1)+size(ftg2.powspctrm,1)))= 2;
> cfg.design = design;

> The results of this CBPA are saved as [BAND]_ftstats_[Yes/No]SpatNorm.mat in ::DataDir::/EEG_GroupOutput/envelope/figs_[CollatedFileNameHere]/. NOTE: because the Monte Carlo method involves random re-sampling, it is advised that if you perform CBPA for a manuscript (or other reproducible analysis) you manually make a copy of the ftstats output file and keep it with your manuscript files. This is because if you re-run PSGpower in the future and accidentally overwrite your ftstats output file, you will not be able to recover the exact results you reported in your manuscript. (Programmer’s note: should add a unique token or something, at least a date, to prevent future overwriting of unrecoverable Monte Carlo shuffles. Is there any way to store a reproducible version of the Monte Carlo shuffle?)

> 15) If significant difference clusters are found by CBPA, the clusters are plotted in three separate figures: one overlaid over the Group 1 grand average, one overlaid over the Group 2 grand average, and one overlaid over the Group 1 grand average – Group 2 grand average difference map. These CBPA figures are saved to disk in ::DataDir::/EEG_GroupOutput/envelope/figs_[CollatedFileNameHere]/, using the naming convention [BAND][GroupName][BAND]_[Yes/No]SpatNorm.[fig/png].

> In these CBPA figures, cluster valence and reliability is indicated both in the figure title, and via electrode color. Electrodes in significant (p < 0.025) positive clusters are plotted in black, electrodes in significant negative clusters are plotted in red. Any marginal clusters present in the stats output are plotted in cyan (positive) or magenta (negative).

> 16) The Group 1 grand average – Group 2 grand average difference map is plotted again (without clusters) in EEGLAB’s topoplot style. This can be helpful for comparing electrode locations in the Fieldtrip figures against the EEGLAB style plot. (Programmer’s note: Need to finish checking whether a location distortion is occurring in the internal port to Fieldtrip style locations, and correct if so).

> [/BANDLOOP2]

### Notes on script scopes
#### ENVW_CollateOrLoadEnvelopes
In addition to passing the ‘toview’ structure on to later scripts, this script saves the collated envelopes to disk (if collatenew was chosen). This file is saved a single .mat file containing all participants processed in the current batch, and it is stored in ::DataDir::/EEG_GroupOutput/envelope/. The .mat file contains a single variable (‘toview’), and is named using the convention [outdir 'CollatedEnv_toview_' catbands_suf '_' truemeasure(1:3) '_' datestr(now, 'yyyy-mm-dd')...
        '_' avgacross 'avg', envoutsuffix, '.mat'], where catbands_suf is a string concatenating the first letter of each frequency band in the file. This is true for both averaging across channels, and across time.

#### ENVW_PlotAndQuantify
Plots the envelopes to screen as a figure. Does not currently save the figure anywhere. Extracts statistics of multiple kinds, writes to a .csv file in ::DataDir::/EEG_GroupOutput/envelope/.

# Step 3: Select bands and stages

In Step 3, you can select which frequency bands to loop your chosen analysis module over, and within each chosen frequency band, which sleep stages should be included in analyses. For each frequency band you choose, you can use the default lower and upper frequency limit settings, or specify your own using the Frequency Bandwidth input boxes. Additionally, the Step 3 panel allows you to specify the artifact threshold (in μV)
to use for each frequency band (in modules that perform artifact detection using the Artifact Threshold input boxes.

The preset frequency band options parcellate the bandwidth from 0.1 - 50 Hz as follows: subdelta (0.1 - 0.5 Hz), delta (0.5 - 4 Hz), theta (4 - 8 Hz), alpha (8 - 12 Hz), beta (16 - 30 Hz), and low gamma (30 - 50 Hz). You may also select the more broadband "Full Band" (0 - 80 Hz) and "Sleep Band" (0.5 - 20 Hz) options, which may be useful for some modules. Of course, you can also define any custom band you wish by changing the default options using the input boxes, but keep in mind that the selected band name will be used to identify saved files and extracted statistics even if your custom settings no longer align with the canonical band definition.

To select which sleep stages to process, use the Sleep Stages checkboxes in the row of a selected frequency band. For convenience, you can click the "All Stages" button to check all checkboxes for all currently selected frequency bands. The checkbox labels correspond to sleep stages as follows: N1 = Non-rapid eye movement (NREM) stage 1 sleep; N2 = NREM stage 2 sleep; N3 = NREM stage 3 sleep; N4 = NREM stage 4 sleep; R = Rapid eye movement (REM) sleep; W = Wake. Note that the distinction between N3/N4 sleep is deprecated under current AASM sleep staging guidelines, but the option for N4 is provided in PSGpower for compatibility with older sleep staging metadata.

The Step 3 panel is dynamic, and enables or restricts specific choices (or changes defaults) as different analysis modules are selected in Step 2. For example, selecting Power (Hilbert) in Step 2 allows the selection of any frequency band and sleep stage combinations, the input of custom frequency band limits, and the input of per-band artifact thresholds in Step 3. Selecting the related Envelope Viewer module in Step 2 however, enables the selection of frequency bands by name but restricts all bandwidth, sleep stage, and artifact threshold options in Step 3, because those aspects of the envelopes cannot be altered by Envelope Viewer after they are created by Power (Hilbert). As a more extreme example, selecting the Spindle Detection (Ferrarelli) module in Step 2 restricts all options in Step 3, because per the original algorithm that module is hardcoded to find spindles in NREM2+ in a specified sigma frequency band. The Step 3 panel updates to reflect this design when Spindle Detection (Ferrarelli) is chosen.

![image](https://user-images.githubusercontent.com/6626048/171499631-819c04f5-24a1-4206-a0ab-fc9364357a1f.png)

_**Figure 29 - Step 3 panel when Power (Hilbert) is selected**_

# Step 4: Other settings

In Step 4, you can indicate how to re-reference the EEG data during common preprocessing, change how PSGpower displays graphical output, and choose to perform a series of optional data processing steps (including custom preprocessing).

![image](https://user-images.githubusercontent.com/6626048/171489822-7993ac9b-dbc2-4200-8ad4-68683fdffa13.png)

_**Figure 30 - Step 4 panel with all options visible**_

## Re-referencing
Re-referencing the EEG data is an obligatory step in the PSGpower processing pipeline (see Fig 31 for an overview of PSGpower processing steps detailing obligatory vs. optional). You can choose to re-reference your data to the averaged mastoid ('AvgMast'), to the contralateral mastoid ('ContraMast'), or to any electrode or combination of electrodes that you select ('Custom'). The AvgMast and ContraMast options depend on your mastoid channels being named "M1" (left mastoid) and "M2" (right mastoid); if that is not the native format of your recordings, you can insert code into your Preprocessing_Settings.txt file that renames your mastoid channels to "M1" and "M2". Note that in the EEGLAB format PSGpower uses to store recordings during processing, the channel names are stored in EEG.chanlocs.labels. So if your mastoid channels are the 13th and 26th channels in your dataset, you could use the following code to rename them as part of your custom preprocessing:

`EEG.chanlocs(13).labels = 'M1';`

`EEG.chanlocs(26).labels = 'M2';`

The AvgMast option is self-explanatory, and re-references by subtracting the average of your M1 and M2 channels from all electrodes, including M1 and M2. 

The ContraMast option identifies the side of the scalp by the electrode name, which requires your electrode names to match the general 10-20 conventions of "odd numbers on the left" and "even numbers on the right". All electrodes on the left side of the scalp are re-referenced by subtracting the right mastoid (M2), all electrodes on the right side of the scalp are re-referenced by subtracting the left mastoid (M1). For midline electrodes (i.e., those with labels ending in "z"), re-referencing alternates between using M1 and M2 based on ordinal position of the midline electrodes in the recording.

**NOTE: The ContraMast option is currently only implemented for recordings with ≤ 20 EEG channels, and may malfunction if there are channels with names other than [10-20 locations, 'EOG', or 'CHIN']. This option is being rewritten and will be more flexible in the next bugfix release.**

The Custom option creates a dialog to choose the desired reference electrode(s), then re-references all electrodes by subtracting the average of the chosen electrode(s).

![image](https://user-images.githubusercontent.com/6626048/171490789-f2ea92b7-4e8a-469a-99da-1b9cca07c409.png)

_**Figure 31 - Overall PSGpower structure (adapted from Fitzroy & Spencer, submitted _SoftwareX_). Each participant’s data first undergoes the common preprocessing steps, indicated here with grey shading. The final two steps of common preprocessing (bandpass filtration and stage time restriction), and all module-specific data processing, are repeated for each frequency band requested in the PSGpower GUI. After all individual participants have been processed, any group-level processing or statistical comparisons included in the chosen analysis module are performed.**_

## Image mode
You can use this radio button selection box to decide whether PSGpower automatically saves and closes all images ('Autoclose', good for batch processing), or pauses on each plotted image until the user closes it ('Pause', good for interactive data review). Note that some modules override this choice in PSGpower v1.0, but over time all modules should be brought into compliance with the user's selection here.

## Optional settings
### Force recreation of EEGLAB .set files
Generally, it is safest to have PSGpower reload raw data from disk and convert it to EEGLAB format anew each time you run the program. To do so, leave this checkbox in its default checked state.

However, sometimes you may want to save time by reloading the EEGLAB .set/.fdt files that were saved to disk on your last run of PSGpower, rather than creating new ones. This approach can be efficient, but does run the risk of loading data that does not match your selections in the GUI (if the choices on your previous run were not the same). This can result in sneaky errors in your dataset, so it should only be performed if you are sure you are comfortable with what is going on behind the scenes. If you understand the risks and want to load previously created .set/.fdt from disk anyway, uncheck this checkbox. PSGpower runs some automated evaluations in this case to ensure your loaded data matches your expectations (e.g., checking the filenames, estimating the likelihood of averaged mastoid reference), but these evaluations are far from foolproof, so use caution.

### Run and save ICA decompositions
Independent components analysis (ICA) is a processing step included in many wake and sleep EEG analysis workflows. If you check this box you can perform ICA on your dataset using EEGLAB as part of batch processing. None of the currently released PSGpower modules make use of these ICA weights, so this option is only useful if you have your own plans for what you will be doing with ICA, but it may help save time to run ICA as part of your PSGpower batch processing. If so, check this box. Note however in Figure 31 that ICA happens prior to the application of stage time restrictions indicated in Step 3, so the ICA weights are not stage-time aware.

### Interpolate manually identified bad channels
Bad channel interpolation (BCI) is a common method for dealing with noisy, detached, or otherwise malfunctioning electrodes in a recording. This can be particularly useful in long overnight sleep recordings. To apply BCI to your dataset, check this box, then click the BCI Settings "Import" button to load a *_ARBCI_Settings.txt file you have created defining the channels to interpolate for each participant in your processing batch. The ARBCI_Settings.txt file must follow a specific format, defining a variable named "pidbcichans" as follows (this information is also found in the Example_ARBCI_Settings.txt file in the /documentation/ subfolder):

`pidbcichans = {'PSG101', 'CCP2h'; 'PSG102', 'CZ|C1'; 'PSG103', 'FCC1h'; 'PSG104', 'C3|FCC2h'; 'PSG105', 'AFF1h'; 'PSG106', 'CCP2h'; 'PSG107', 'CCP2h'};`

Note that pidbcichans is a two-column cell array with a single row for each participant. The first column contains participant IDs (referred to as 'pid' throughout the PSGpower code), the second column contains a list of bad channels separated by the | operator.

### Preprocessing settings
If you have custom preprocessing code to add to the PSGpower batch loop, click the Preprocessing Settings "Import" button to load the *_Preprocessing_Settings.txt file containing your code. As a reminder, the Preprocessing Settings file can contain any EEGLAB, ERPLAB, or base MATLAB code that you wish to use, so the EEGLAB and ERPLAB scripting tutorial pages could give useful guidance on what tools you might want to apply here.

### Downsampling
High sample rate recordings take more memory, which can present computational difficulties when dealing with long (e.g., overnight) recordings or high electrode counts. If your recordings have a high (> 500 Hz) sampling rate, PSGpower will offer the option to downsample the recordings to a lower rate of your choosing. This is generally recommended unless you are performing specific analyses that rely on high sample rate data (e.g., ABR), in which case you are already aware that you should not downsample. Note in Figure 31 that if selected, downsampling happens immediately after the data are initially loaded, and therefore affects all downstream processes.