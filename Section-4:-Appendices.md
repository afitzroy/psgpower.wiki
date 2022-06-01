# Appendix A: Troubleshooting tips
The best way to troubleshoot issues with PSGpower is to isolate which participant/frequency band is causing the issue. If you encounter a crash, read back through the output at the MATLAB command window to infer which participant/frequency band it was processing. Keep in mind that if you see ‘Saving dataset…’ before your crash, that probably means it crashed on the participant FOLLOWING the last one mentioned in the command window output.

PSGpower requires an .edf file or .vhdr/.vmrk/.eeg fileset containing EEG/PSG data, and a .txt file or .mat file containing sleep stage notations for each participant. If the program crashes when trying to run a particular participant, make sure you have both of these files/filesets in the correct location and named appropriately as described in the above section ‘Prepare your data’.

PSGpower is work-in-progress software, so please remember to make sure that you are using the most up-to-date version of the program when you begin your work.

If you have ensured that you have correctly named EEG and sleep stage notation files for every participant you are trying to process, and if you have re-read this manual to ensure that you are following all other steps appropriately (including using the most up-to-date PSGpower), please post a bug report in the [Issues section](https://github.com/afitzroy/psgpower/issues) of this repository. When you post, please provide a screenshot of the error message you are getting, along with as much information as you can provide regarding what steps lead you there.

# Appendix B: Quality control
When using the Power (Hilbert) approach to extract amplitude envelopes, I recommend checking your data at four times during the processing stream:

## Step 1
Open each raw EEG file in EDFbrowser or EEGLAB, and scrub through the entire file looking for bad electrodes, electrode disconnects, or other large scale issues. Pay especially close attention to whichever channels you will be using for re-referencing (almost always the mastoids). Take notes on any bad channels, disconnects, or other odd events, and on any regions of time for which your reference channels (e.g., mastoids) are bad. Make sure that you do not average any channels into your final envelopes (or extract statistics from them) if they are bad in any participant.

## Step 2
After running the Power (Hilbert) module, open the automatically generated “<Participant ID>_reref.set” files in EEGLAB and inspect through the file, again looking for bad channels or events. Confirm that the expected re-referencing was completed (i.e., the reference channel/channels should be at or very close to zero for the entire recording), and double check to see if bad regions of the reference electrode recordings were propagated out across other channels at any time.

## Step 3
Open the saved amplitude envelope .set files (e.g., “<Participant ID>_delta.set”, “<Participant ID>_sigma.set”) in EEGLAB and inspect through the files. Check to ensure that the amplitude envelopes seem sensible, and that there is not any unexpected artifact in your amplitude envelopes. A good check is to pay attention to whether the magnitude of the amplitude envelope changes in sensible ways in different sleep stages (e.g., delta envelopes are higher in N3 than N1, or sigma envelopes are high in N2 but silent during REM).

## Step 4
Inspect the final channel-averaged envelope figures from Envelope Viewer. Do the envelopes “make sense” relative to the hypnograms? Does delta increase where it ought to, in N2 and especially N3? Does sigma decrease where it ought to, in REM? Do you notice any retained artifact (large transient spikes, envelope not laying flat on x-axis [persistent offset])? If so, try experimenting with the artifact settings in PSGpower and the Envelope Viewer module to improve your outcomes.

# Appendix C: Recommended “basic” workflow
Every experiment is different, and every dataset requires unique consideration. However, some guidelines can be recommended for a “basic” pass through your data to understand what is going on in the microstructure. Here is my current default set of recommendations for how to best use the different modules of PSGpower in concert (and please share with me your other suggestions!):

## Get a sense of what frequencies are important in your data
After your data are organized, run the Spectra (FieldTrip) module. Doing so will produce figures like the one shown below, with one figure per subject (the different lines in the below figure are the different channels from one 128-channel recording). Bumps will likely be evident in the delta, theta, and sigma ranges, giving you a sense of what frequencies to further analyze in your dataset. In the below figure, the participant is showing a peak in delta activity near ~0.75 Hz, a sort-of-peak in theta activity at about 6 Hz, and two sigma peaks at roughly 12 Hz and 14 Hz (which likely correspond to slow and fast spindles). Knowing what specific frequencies slow wave activity (delta) and spindles (sigma) have in your dataset can be useful for maximally capturing your data. 

![image](https://user-images.githubusercontent.com/6626048/171056921-0414beb1-4951-44ae-b687-30292bad5c83.png)

After the per-subject Spectra (FieldTrip) figures are created, PSGpower will create a group average figure for as many groups as you define as shown in the below figure (older adult average is in red, young adult average is in blue). If you define two groups, PSGpower will compare them using cluster-based permutation analyses (http://www.fieldtriptoolbox.org/tutorial/cluster_permutation_freq/), leading to ready-to-report statistics (solid horizontal bars in the below figure show statistically different regions [p < 0.05], dashed bars show trending differences [0.5 <= p < 0.1]; the topographical histogram of each bar is shown as a scalp map below the spectra plot). This can be a very powerful and quick analysis approach for comparing two groups in the frequency domain. 

![image](https://user-images.githubusercontent.com/6626048/171056954-e7a62aa2-7e6e-4f92-afbc-2ab56fb57958.png)
![image](https://user-images.githubusercontent.com/6626048/171056963-2bca555e-e2c3-4514-a03a-1ac39cff244d.png)

## Quantify amplitude/power in appropriate frequency bands using full-recording channel-averaged amplitude envelopes
Run the Power (Hilbert) module. Choose to analyze at least the delta and sigma frequency bands, and potentially the subdelta and theta bands as well if you have the processing time (or hypotheses about these bands). Adjust the default boundaries of these processing bands (e.g., 12 – 16 Hz for sigma) based on what you observed in your dataset using the Spectra (FieldTrip) module (if you have multiple sigma bumps, consider running this step twice- once for fast spindles, once for slow). Create your envelopes using all sleep and wake stages present in the data; this will allow this step to help vet the quality of your data, as described in the above “Quality Control” section.

When Power (Hilbert) is complete, run Envelope Viewer to view and quantify your envelope files. When given the choice, average your envelopes over channels to get a single time-domain envelope per subject. If you have a priori hypotheses about where you will find your signal (e.g., frontocentral for sigma), choose a restricted montage over which to average your envelopes. If you do not, choose to average envelopes over all EEG channels (so, omit mastoids, EOG, and EMG/Chin channels). When Envelope Viewer completes, you will get an envelope plot like the one shown below. These plots are very helpful for assessing the quality of the data at all included channels (because they show the entire recording averaged over all included channels), and sometimes for assessing your sleep staging. Notice the gradual ramping up of delta during NREM3 (dark blue sections of the hypnogram) in the delta envelopes, and the clear silencing of sigma during REM sleep (green sections of the hypnogram) in the sigma envelopes; this can provide a "glanceable" evaluation of staging across an entire recording at once. 

![image](https://user-images.githubusercontent.com/6626048/171057155-837b63ba-9689-4a9f-a173-aacac3663c26.png)

After running Envelope Viewer, statistics based on your envelopes are available in a .csv file created in your data folder. Use the “IntPow” and “NormIntPow” measures to respectively assess overall amplitude (IntPow) and amplitude density (NormIntPow) of delta, sigma, etc. in the different sleep stages across your participants. Use R/SPSS to analyze these statistics as you see fit. Lather, rinse, publish, repeat.