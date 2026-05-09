#Project: Radial Velocity Cross Correlator for LCO#

**Motivation**

Radial velocity measurements are key for understanding many different types of stellar systems in astrophysics, particularly those with multiple gravitationally bodies. To determine a system's radial velocity, the spectrum of a star is collected, and the Doppler shift between it and a template spectrum with known velocity relative to the Earth is found. For my current project, I collected a number of spectral observations using the Las Cumbres Observatory (LCO) on a large set of stars, and the spectra were put through LCO's BANZAI data pipeline, which is intended to determine the radial velocity in each observation. For most of the observations, the BANZAI pipeline worked well and seemed to calculate the radial velocity accurately, but for some spectra (~10 percent) the pipeline failed and returned unphysical values. In some of these cases, the spectral data was simply poor, but in other cases, we believed that the data itself appeared fine (at least visually) and the pipeline failed for some unknown reason. This tool was made for the purposes of accurately determining the radial velocity where the LCO pipeline failed.

**Introduction**

This code takes two 1D echelle spectra from LCO telescopes as input. One of these spectra is the spectra for which the LCO pipeline failed and radial velocity must be determined (referred to as the observational spectra). The other is an observation of the same star for which the LCO pipeline successfully determined the radial velocity (referred to as the template spectra). It performs cross correlation and calculates the radial velocity of the observed spectra using the known radial velocity of the template spectra.

The tests for this project are outlined in the testingNotebook.ipynb file in the Testing folder.

AI Disclosure: I used AI for some debugging and help showing me how to implement some of the equations from the proposal/ improving them. For example, my radial velocity values were consistently slightly off from expected results until AI recommended I add an additive scaling term to my Gaussian model, which fixed the issue.