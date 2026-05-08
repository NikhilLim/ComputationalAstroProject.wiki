**Overview**

This project is built in Python. It has three main files: data_prep.py, ccf.py, and radialVelocityCalc.py. The first two modules respectively have many functions that cover data reading/preparation and computation of radial velocity values. The radialVelocityCalc.py bridges the gap between the two, calling their respective functions and outputting results.

**data_prep.py**

This file primarily contains functions for loading the spectra files, reading the data, and preparing it for cross correlation through interpolation. It transforms FITS tables into workable numpy arrays.

* readingAndReadyingData(fileAddress). 
This function takes as an input, the address of the spectrum file, which is assumed to be in the .fits format. The function opens the file, and extracts the flux and wavelength values from the echelle spectra row by row, removing non-science data (data from calibration). It also removes other bad points from the data, particularly by calling the sigmaclipping function. The function then orders and returns two numpy arrays: the associated wavelength and flux values. 
* sigmaclipping(wavelengths, fluxes, alpha, tolerance, maxIterations). This function is called internally by the readingAndReadyingData function. It cleans the data by identifying and removing non-physical spikes that could skew the cross-correlation results. 
* makeOverlap(observedWavelengths, observedFluxes, templateWavelengths, templateFluxes). This function takes the template and observed spectra, and only keeps the parts where they overlap in wavelength range. Points where they don't overlap would not be very valuable during cross correlation and would add significant run time depending on file size.
* interpolation(observedWavelengths, observedFluxes, templateWavelengths, templateFluxes). This function takes the two spectra as numpy arrays and performs interpolation to put them on the same wavelength grid; it makes observed and template fluxes points that are associated with a common wavelength array. This wavelength array is logarithmic, as this allows for easier linear velocity calculations.

**ccf.py**
