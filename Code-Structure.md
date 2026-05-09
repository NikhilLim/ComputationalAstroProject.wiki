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

This file contains most of the math required to perform cross correlation and calculate radial velocity. It finds pixel/wavelength shift between the observed and template spectra that maximizes a gaussian function fit to the cross correlation values.

* maxLagRange(velocityMax, wavelengthGrid). This function determines the pixel/wavelength shifts that the cross correlation will be performed over. Without this, the code was taking forever because it had to loop through too many pixel shifts. It limits the code to outputing physical radial velocities as well.
* performCCF(observedFluxes, templateFluxes, wavelength). This function performs the cross correlation. It iterates through the lag range, sliding the template spectrum around. It returns the cross correlation value, which is basically a total of pixel "crossover" between the two spectra at any given lag.
* least_squares_fit(x, y, model, guess), gaussian(k, A, k0, sigma, C), fitGaussian((lags, ccfValues). These functions together lay out the gaussian form that the cross correlation values will be fit to and uses least squares fitting and an initial guess to get the parameters for a gaussian curve that best models the cross correlation data.
* calculateFinalRV(k0, wavelengthGrid, templateRV, barycorrObs, barycorrTemp). This function uses the results of the gaussian fitting and the template's radial velocity to find the observed radial velocity. It also factors in the barycentric correction of both observations.
* rvError(observedFluxes, templateFluxes, wavelengthGrid, A). This function calculates error on the radial velocity. It uses the fluxes, the result of the gaussian fitting, and it approximates a derivative numerically in the process.

**radialVelocityCalc.py**

This is essentially the main file that bridges the two other files. It has a main function that takes the command line inputs, calls the other files' functions, and outputs the results. It also has a helper function that reads the input files' headers to find the barycentric corrections to apply and template velocity.