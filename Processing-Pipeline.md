# Overview
The Spoke processing pipeline for each of the three current display modes, as of version 1.0:
![image not found](https://github.com/JaneliaAPIG/spoke/blob/master/wiki/pipeline.png)

# Description
A brief description of each of the processing stages during each timer period:

## Stage 1: Read Data
A chunk of raw data (typically equal to timer period) is read from a SpikeGLX remote connection.  

## Stage 2: Global Mean Subtraction
Optional feature of global mean subtraction (to correct for channel DC offset variation) applied to current raw data chunk.

## Stage 3: Filter Data
Optional feature of bandpass filtering applied to current raw data chunk.

After this stage, the processed raw data chunk (via Stage 2 & 3) is formed into the 'fullData' buffer for subsequent periods. This data may be combined with data from prior processing periods, as needed to complete processing of data snippets spanning periods (e.g. storage & display of a waveform snippet 

## Stage 4: Detect Spikes & Stimulus
Detection of signal threshold crossings spike(s) and/or stimuli in the fullData buffer, as needed for the current display mode.

## Stage 5: Data Reduction 
Compute reducedData from the fullData buffer, based on the detected spikes & stimulus. The reducedData per mode depends on the display mode selected: 

* Spike-triggered Waveform mode: 
* Stim-triggered Waveform mode:
* Raster mode:

## Stage 6: Data Display


## Stage 7: Update Baseline Statistics

