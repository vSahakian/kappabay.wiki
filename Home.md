Welcome to the kappabay wiki!

# Code Workflow and Overview

The main steps to this code are:
## 1. Waveform Pre-processing
Download event and station catalogs. 
Download waveforms for every permutation.
Cut, compute source to site distance, compute SNR, create flatfiles with only good records that pass through QC goals.

## 2. Compute Spectra
Compute spectra for each record, Rij (for earthquake i, station j), using mtspec. Correct by distance.
**LINK HERE**

## 3. Invert Spectra for Event and Site Spectra
Using a version of Andrews (1986), decompose all record spectra Rij into one spectra per event i, and one spectra per station j.
See Alexis Klimasewski's code [here](https://github.com/aklimase/site_spectra) and paper (Klimasewski et al., 2019. **LINK HERE to website**) for more.

## 4. Compute Kappa from Site Spectra
Using the method of Klimasewski et al. (2019) **LINK HERE to website for paper**, fit A = A0 * e^(-pi f kappa) to each site spectra to obtain Kappa.


# Scripts
This is a first pass description of what I think the scripts are doing.
Check out Lexie's README for a description of her code, [and on github](https://github.com/aklimase/site_spectra).

1. I think parallel_data.py should download waveforms, but it looks like perhaps this wasn't being used?
2. It looks like instead SNR_10.py and other SNR **.py were being used to download waveforms.
3. The downloaded waveforms were placed in: 
internship/data/events/SNR_*/waveforms/. The downloaded event information went into a flatfile, stored in internship/data/events/SNR_*/SNR_*_file.csv
4. It looks like to run steps #2, #3, and #4 above in the workflow (compute spectra, invert spectra, compute Kappa), Lexie's original code was being modified for each run and re-saved, which can be found in the directory "turtle_kappa".
