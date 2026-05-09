**Inputs**

Prior to use of this code, one must ensure that the inputs have the correct form. The code takes the observed and template spectra as .fits or .fits.fz files. It is also hardcoded to read LCO echelle spectrographs; it looks at the specific headers that LCO puts on the echelle spectrographs to identify the science data, and it goes through the flux values row by row. The data outputs of other telescopes most likely will not work, but if one were to just change how the readingAndReadyingData function takes in data, the rest of the code will still work on other types of spectral data. Also, both .fits files must have headers with the label 'BARYCORR' that list the barycentric correction, and the template .fits file should have a 'RV' header that lists its known radial velocity.

**Running the code**

Once the code is cloned, to run it, the terminal input from the location of the files is: python radialVelocityCalc.py templateFilePath observedFilePath

One thing to note is that the code limits the possible velocity values to 200 km/s. One can change the value in the performCCF function in ccf.py from 200 to the desired value. For the LCO data and most stellar spectra, 200 km/s is most likely more than enough, but changing this value may be required in some specific cases.

**Outputs**

The code prints the radial velocity of the observed spectrum and associated error to the terminal. Both of these values are in meters per second. The code also saves a graph of the cross correlation values vs. pixel lag with the gaussian fit plotted over it as ccf_plot.png.