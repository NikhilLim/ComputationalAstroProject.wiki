**Data Preparation**

The spectral data that is initially read possibly had large spikes in flux. These spikes could possibly drown out the other spectral data when cross correlation is performed, so sigma clipping is applies using the following formula that is iterated until the peaks have been sufficiently cut (there is also an arbitrary max number of iterations set to prevent infinite loops).

$$
\|F_j -median(F)|| \ge \alpha\sigma\
$$


where:
* $F_j$ is the flux of a given pixel,
* median(F) is the median of the flux distribution
* $\alpha$ is the standard deviation of flux
* $\sigma$ is a user defined threshold. This is set to 0.000001 in the code because that worked well for the LCO data I was testing with.

When working with radial velocities, it is much easier to work with log-scale wavelengths; in log scale, a linear change in velocity corresponds to a linear change in pixels in the wavelength array. It is also necessary for both observed and template fluxes to correspond to the same wavelength array. For that reason, interpolation is done according to the following equations

$$
\lambda_{j}' = \lambda_{min}*\exp(j\frac{\ln( \lambda_{max})-\ln(\lambda_{min}) }{N-1}) , \quad j = 0, 1, \dots, N-1,
$$
 
where 
* $\lambda_{max}$ and $\lambda_{min}$ are the maximum and minimum wavelength values of the grid 
* $N$ is the total number of wavelength and flux points

$$
F'(\lambda'_j) = F_i + \frac{F_{i+1} - F_i}{\lambda_{i+1} - \lambda_i} \, (\lambda'_j - \lambda_i), \quad j = 0, 1, \dots, N-1
$$

where 
* $F'(\lambda'_j)$ is the interpolated flux at the resampled wavelength 
* $\lambda$'j, $F_i$ and $F_{i+1}$ are the original flux values at the two nearest original wavelengths $\lambda_i$ and $\lambda_{i+1}$

**Cross Correlation**
To ensure the code doesn't take too long, a pixel lags cutoff is used; the only velocities the code looks at are physically possible. The relatively arbitrary physical cutoff chosen was 200 km/s. To find the pixel lags within this range the code uses the following formula, rearranged.

$$
\ln \lambda_{\mathrm{obs}} = \ln \lambda_{\mathrm{rest}} + \ln \left( 1 + \frac{v}{c} \right)
$$ 

where 
* $\lambda_{\mathrm{obs}}$ is the observed wavelength
* $\lambda_{\mathrm{rest}}$ is the rest-frame wavelength
* $v$ is the velocity of the source
* $c$ is the speed of light.

To determine the wavelength shift that will most align the two spectra, the cross correlation function is calculated according to the following function. For each pixel lag, the template spectrum is shifted by that amount, the template flux and observed flux at each point are multiplied together, and they are summed. The general idea is that the shift that causes the most overlap in the fluxes will have the highest associated cross correlation value.

$$
\text{CCF}(k) = \sum_{j} F'_{\text{obs}}(j) \cdot F'_{\text{temp}}(j - k)
$$

where
* $F'_{\text{obs}}(j)}$ and $F'_{\text{temp}$ are the resampled fluxes of the observed and template spectra
* k is the pixel lag

There is a possibility that the true best shift is not the discrete one with the highest cross correlation but actually somewhere between two values. For this reason, the data is fitted to a Gaussian function given by the following equation using least squares fitting.

$$
\text{CCF}(k) \approx A \exp\!\left(-\frac{(k - k_0)^2}{2\sigma_k^2}\right) + C
$$
where 

* A is the amplitude
* $k_0$ is the peak lag in discrete pixel units
* $\sigma_k$ is the width of the Gaussian
* C is a linear factor

Finally, using the mean (peak) shift of the Gaussian, the following formula can be used to determine the final radial velocity of the observed spectrum. The barycentric correction for both spectra must be added to account for the Earth's velocity around the Sun as each observation was conducted. 

$$
RV = c \left( e^{k \frac{\ln( \lambda_{max})-\ln(\lambda_{min}) }{N-1}} - 1 \right) +RV_0 + B_O - B_T
$$

where 
* RV is the observed radial velocity 
* $RV_0$ is the known radial velocity of the template
* $B_O$ is the barycentric correction of the observed spectra
* $B_T$ is the barycentric correction of the template spectra
