**Overview**

This project is built in Python. It has three main files: data_prep.py, ccf.py, and radialVelocityCalc.py. The first two modules respectively have many functions that cover data reading/preparation and computation of radial velocity values. The radialVelocityCalc.py bridges the gap between the two, calling their respective functions and outputting results.

**data_prep.py**

This file primarily contains functions for loading the spectra files, reading the data, and preparing it for cross correlation through interpolation. The first function of this file to be called is readingAndReadyingData. This function takes as an input, the address of the spectrum file, which is assumed to be in the .fits format. The function opens the file, and extracts the flux and wavelength values from the echelle spectra row by row, removing non-science data (data from calibration).  It then orders and returns two numpy arrays: the associated wavelength and flux values. In this process, it calls the sigmaclipping function