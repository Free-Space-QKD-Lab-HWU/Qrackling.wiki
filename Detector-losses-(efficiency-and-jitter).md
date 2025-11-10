# Detector variety
There are a large number of single photon detectors available on the market, from Photo-Multiplier Tubes (PMTs) to Single Photon Avalanche Diodes (SPADs) and Superconducting Nanowire Single Photon Detectors (SNSPDs), each using a different mechanism to detect photons. Within each of these classes there is also variety caused by different materials, coupling, sizes and electronics.

The mechanics of detection and material variation are not important to Qrackling. Instead, we look to describe each detector with a sufficient set of characteristics which let us predict performance:
* Detection efficiency (which is a function of wavelength)
* Timing jitter (which is a probability distribution in time)

# Detection Efficiency
Each detector has a probability that an incident (and correctly coupled) photon will cause a detection. This is usually a function of wavelength as it requires a material to absorb a photon. This function is stored as a pair of vectors, one of wavelengths (in nm) and one of efficiencies. These are then linearly interpolated to calculate an efficiency at a particular wavelength. An example from a silicon SPAD is below:
<img alt="detection efficiency graph" src="https://github.com/user-attachments/assets/b85ad1bc-9763-41fe-b253-7c33778f4627" />

# Timing jitter
Timing jitter describes the variation in delay between a photon arriving and being detected. This is caused by inconsistencies in the detection mechanism, such as [SNSPD geometry](https://doi.org/10.1515/nanoph-2020-0186) or [how large a SPAD area is used](https://doi.org/10.1049/qtc2.12091).
The result is a continuous probability distribution $p(t)$.

Although there is a delay between photon arrival and detection, it is indistinguishable from channel delay and does not affect the system. Therefore, arbitrarily, we set the delay jitter distribution to have a mode (maximum value) of zero, such that 

$$p(0)>=p(t) \quad \forall t.$$

The reason that jitter causes loss is time gating, in which a detector is only turned on (or detections only considered in post-processing) if it arrives in a given 'time gate' around the expected arrival time. This allows background noise to be rejected, but at the cost of rejecting some signal detections. The rejected signal detections are those which occur outside of the time gate.

A time gate which is aligned with the mode of the jitter distribution is optimal for:
* $\tau << timescale \ of \ p(t)$ or
* symmetric $p(t)$

For a time gate duration $\tau$ which is aligned with the mode:

$$P(detected) = P(-\frac{\tau}{2} < t < \frac{\tau}{2}) = \int_{-\frac{\tau}{2}}^{\frac{\tau}{2}} p(t) dt$$

$$P(not \ detected) = P(t < -\frac{\tau}{2}) + P(\frac{\tau}{2} < t) = \int_{-\infty}^{-\frac{\tau}{2}} p(t) dt \ + \ \int_{\frac{\tau}{2}}^{\infty} p(t) dt$$

The loss imposed by jitter is therefore $P(detected) = 1 - P(not detected)$. In practice, this is calculated using numerical integration. An example of the jitter distribution of a silicon SPAD and the time gate which it is exposed to is shown below:

<img alt="jitter pdf" src="https://github.com/user-attachments/assets/9c8af4e4-63a6-4c3e-a567-07dcd9ef47fa" />

# QBER due to jitter
Note that jitter can also cause errors if a photon is detected in the _incorrect_ time bin. This depends on the relationship between the jitter distribution and the repetition rate (or, equivalently, period $T$) of the channel (as shown above). This is a source of error rather than loss, but is considered here to take advantage of the above figure.

$$P\left(error \ due \ to \ jitter\right) = \frac{1}{2} P\left(photon \ detected \ in \ incorrect \ time \ gate\right)$$

Where $\frac{1}{2}$ is the probability of a random detection being incorrect.

$$P\left(error \ due \ to \ jitter\right) = \frac{1}{2} \left(P(T -\frac{\tau}{2} < t < T + \frac{\tau}{2}) + P(2T -\frac{\tau}{2} < t < 2T + \frac{\tau}{2}) + ...\newline + P(-T -\frac{\tau}{2} < t < -T + \frac{\tau}{2}) + P(-2T -\frac{\tau}{2} < t < -2T + \frac{\tau}{2} +) + ...\right)$$

$$P\left(error \ due \ to \ jitter\right) = \frac{1}{2} \sum_{k=-\infty}^{\infty} \left(P(kT -\frac{\tau}{2} < t < kT + \frac{\tau}{2})\right)$$

$$P\left(error \ due \ to \ jitter\right) = \frac{1}{2} \sum_{k=-\infty}^{\infty} \left(\int_{kT-\frac{\tau}{2}}^{kT+\frac{\tau}{2}} p(t) dt \right)$$

In reality of course this summation over an infinite series is limited by the domain of $p(t)$. $p(t)$ is stored as a vector of counts in time bins and a time bin width (it is assumed that the bins are all equal widths). Implicitly, it is assumed that $p(t)$ is zero (or has no domain) outside of the set of time bins described. Therefore, the summation over $k$ is performed to the limits of the domain of the measured jitter distribution. A warning is thrown if the period $T$ is long enough that the range of $k$ is less than +-5.