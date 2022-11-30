# Receiver pointing error

Under normal operating conditions, the FOV of the APT camera should be such that there is an acceptably low probability of losing tracking.

A Kalman filter is the optimal control algorithm for a linear time invariant system such as a camera tracking problem exposed to Gaussian noise in continuous or discrete time.
In this case, the system is exposed to measurement noise- as the determination of position from the camera will be discretised and numerical. It may also be corrupted by other sources of light- yielding impulse noise on the image. As an approximation it is assumed that this noise is a normally distributed 2D error in the observed position of the beacon.

Here we will use discrete time to expose the error resulting from sampling in time.
Denoting
$$X: \ \ \ \text{the state of the system defined by the x and y position of the satellite on the image}$$
$$Y: \ \ \ \text{the observed x and y position of the satellite from some image processing algorithm}$$

## State evolution
$$X_t=I X_{t−1} + V_{t-1} T +C_{t−1}+u$$
for some (locally) constant velocity across the image plane $u$, control signal from motors $C$, sample time $T$ and process noise (disturbance from the predicted velocity) $u$. $u$ can be due to satellite motion changes or nonideal motor response (e.g. encoding errors, discretisation).

## State measurement
$$Y_t=I X_t + w$$
For some measurement noise w due to the algorithm and camera/
To observe $X$ we use an observer $\hat{X}$ which is optimised to estimate the position of the satellite in the image plane despite noise on measurements.

## Estimated state evolution
$$\hat{X}_{(t|t−1)} = I \hat{X}_{(t-1|t−1)} + V_{t−1}T$$ $$\hat{Y}_{(t|t−1)} = I \hat{X}_{(t|t−1)}$$

We also maintain a gaussian distribution which tracks the probability of the state $X$. This is described by a covariance matrix $P$, which is symmetric
$$P_{(t|t−1)}=P_{(t−1|t−1)}+U$$
Where $U$ is the covariance of the process noise

An important variable is the 'innovation' - the difference between predicted satellite position and reality
$$\nu_t=Y_t−\hat{Y}_{(t|t−1)}$$
Then use this to linearly update the state using an optimal Kalman filter

### Update
$$\hat{X}_{(t|t)}=\hat{X}_{(t|t−1)}+ P_{(t|t−1)} (P_{(t|t−1)}+W)^{−1} \nu_t$$
Where $W$ is the covariance of measurement noise $w$
And further, maintain the probability distribution covariance matrix 
$$P_{(t|t)}=P_{(t|t−1)} (I−(P_{(t|t−1)}+W)^{−1} P_{(t|t−1)})$$

### Control
We would optimally use a control signal which keeps the satellite at the centre of the imaging plane by accounting for velocity of the satellite and performing some proportional control.

$$C_{t−1} = − V_{t−1} −K \hat{X}_{(t−1|t−1)}$$

In the case of a Kalman filter being used without an observer, the optimal gain $K$ would be the identity matrix, as the system has no cost function attached to the control signal. This makes sense to use.

$$C_{t−1}^{opt}=−V_{t−1}−\hat{X}_{(t−1|t−1)}$$

In the case that the observer is perfectly accurate

$$\hat{X}_{(t|t)} = X_{t}$$

then the state at the next time step is due only to noise $u$, $X_{(t+1)}=u$.

### Properties of this observer
- This is a dramatically simplified Kalman filter because it has an identity state evolution matrix
- We would expect the process noise $u$ to be uncorrelated in x and y, so $U$ should be diagonal. Similarly, we would expect $w$ to be uncorrelated in x and y, so $W$ should be diagonal. Therefore, we anticipate $P$ being diagonal throughout, representing an ellipse of uncertainty aligned with the x,y axes on the imaging plane.
-  There are to possible cases of dominance.
    - If $||U||≫||W||$ then process noise dominates over measurement noise and we trust the measurements exactly. In this limit

$$\hat{X}_{(t|t)}\rightarrow\hat{X}_{(t|t−1)} + \nu_{t}$$

-
    - If $||W||≫||U||$ then measurement noise dominates over process noise and we do not trust the measurements. In this limit

$$\hat{X}_{(t|t)}\rightarrow\hat{X}_{(t|t-1)}$$

## Innovation probability distribution
The innovation

$$\nu_t=Y_t−\hat{Y}_{(t|t−1)}$$

Quantifies how far away from predicted position the satellite lies. For tracking to succeed this should not exceed half the FOV of the camera in magnitude.
In an optimally programmed kalman filter, the innovation signal is **zero-mean and normally distributed**. Its covariance is described by the matrix
$S=P_{(t|t−1)}+W$
We mentioned earlier that $P$ and $W$ will likely be diagonal as they represent uncorrelated covariances. In this case, we have a probability of losing tracking given by $$P(lose \ tracking)=P(|\nu_t |>FOV/2)=P(|\nu_t |^2>(FOV^2)/4)$$.
This is an approximation- it assumes that the imaging sensor is circular when it will likely be square.

$|\nu_t|^2$  is the sum of the squares of two uncorrelated normally distributed variables. If we further assume that the uncertainty and x and in y is the same (reasonable) then we can treat it as a chi-square distribution with 2 degrees of freedom and $S=σ^2 I$. In this case $σ$ is the variance of a symmettric 2d normal distribution over the x-y image plane.

$$P(|\nu_t|^2>\frac{FOV^2}{4})=P(χ_2^2>\frac{FOV^2}{4σ^2}$$

Using the special case for a 2DOF χ^2 variable $F(x)=1−exp⁡(x/2)$

$$P(lose \ tracking)=exp⁡(−\frac{FOV^2}{8σ^2})$$

Over a long time, the loss this probability of tracking loss creates is

$$Loss=1−exp⁡(−\frac{FOV^2}{8σ^2})$$

Where $\sigma$ is the covariance on the diagonal elements of the innovation matrix.

This looks familiar- it is the expression used to compute loss due to pointing jitter equal to $σ$ in our modelling.

Properties of this probability distribution
- $σ$ is a function of the sample period $T$, we would expect $σ∝T$ for small $T$
- Further, improving the image processing algorithm will reduce σ as it will be dominated by measurement error. The smallest $σ$ could reasonably be expected to be is 1/2 pixel. However this would likely result in pointing performance which doesn’t meet the specification.
- In order to have a small probability of failure over a whole pass, it may make sense to minimise

$$P(lose \ tracking \ in \ a \ whole \ pass)\approx\frac{Pass\ time}{T} \exp⁡(-\frac{FOV^2}{8σ(T)^2})$$

Which is now agnostic to choice of T. However it is clear that reducing T will reduce this probability. The spectre mission specs require that T is lower than 0.2s but this is probably excessive. 100s of Hz could be achieved with fast computing and cameras- though the motors may not keep up with this.

# Transmitter pointing error

Pointing also affects the intensity of the laser in downlink. In this case we must consider the intensity distribution of the downlink signal. A function $f(θ)$ is valid axisymmetric intensity distribution if

$$\int_{\theta=0}^{\theta=π/2} {f(θ) \ 2πsin⁡(θ)dθ}=1 \\ \text{And} \ f(θ)≥0 ∀θ∈(0,π/2)$$

Under these conditions, the power available at an elemental receiver area $dA$ from a laser source is 
$$dP=\frac{P_0 dA}{l^2} ∗ f(θ)$$ $$=\ geometric \ loss ∗ \ APT \ loss$$
Where $P_0$  is the total laser power, $l$ is the link length and $θ$ is the current pointing error. We need some way to account for statistical variations in $θ$.

The above assumptions of having a normally distributed innovation signal apply when the kalman filter is optimally applied in downlink pointing. We therefore assume that in the 2D spatial domain, error is bivariately normally distributed with equal variance in both directions and no covariance (circularly distributed).

Let's represent this innovation error v in 2D by an error angle θ such that $$|v|^2=θ^2$$ If we define pointing jitter $σ$ as the rms error in pointing angle, then the innovation covariance matrix is $S=\begin{bmatrix}\sigma^2&0\\ 0&\sigma^2\end{bmatrix}$.

Such that

$$P(v)=\frac{1}{|S|\sqrt{2π}} \exp(−1/2 v^T S^{−1} v)$$
$$P(v)=\frac{1}{|S|\sqrt{2π}} \exp(−\frac{|v|^2}{2σ^2})$$
$$P(v)=\frac{1}{σ\sqrt{2π}} \exp(-⁡\frac{θ^2}{2σ^2})$$

$\frac{θ^2}{σ^2}$ is the sum of two independent, squared, zero-mean, normally distributed variables, $\frac{θ^2}{σ^2} =\frac{v_1^2}{σ^2} +\frac{v_2^2}{σ^2}$ so is a chi-squared distributed variable. $$P(θ)=P(χ_2^2=\frac{θ^2}{σ^2})=\frac{1}{2σ} \sqrt{\frac{θ^2}{σ^2}} \exp(−\frac{θ^2}{2σ^2})$$ We saw this identically above. It is a coordinate transform of an axisymmetric normal distribution into polar coordinates. Note that $θ^2=|v|^2$ only applies for small $θ≪1$

Then we see loss in the channel due to APT
$$Loss=E[f]=\int_{θ=0}^{θ=π/2}{f(θ)P(θ)dθ}$$

## Gaussian beam
Let's first assume a circular, gaussian beam. This has intensity distribution
$$f(θ)≈\frac{1}{2} \sqrt{\frac{θ^2}{ω^2}} exp⁡(−\frac{θ^2}{2ω^2})$$ Where $ω$ is the 1-sigma width of the emitted beam. In order to approximate the first requirement on an intensity distribution, $ω≪π/2$.
This is met for a directional beam.

Under these conditions $$Loss=\int_{θ=0}^{θ=π/2} {\frac{1}{2ω}  \sqrt{\frac{θ^2}{ω^2}}  exp⁡(−\frac{θ^2}{2ω^2}) \ \frac{1}{2σ} \sqrt{\frac{θ^2}{σ^2}} exp⁡(−\frac{θ^2}{2σ^2})dθ}$$ noting that by definition $θ>0$.

$$Loss=\frac{1}{4σ^2 ω^2} \int_{θ=0}^{θ=π/2} {\sqrt{\frac{θ^2}{ω^2}}  exp⁡(−\frac{θ^2}{2ω^2}) \ \sqrt{\frac{θ^2}{σ^2}} exp⁡(−\frac{θ^2}{2σ^2})dθ}$$

Since $ω,σ≪1$

$$Loss=\frac{1}{4σ^2 ω^2} \int_{θ=0}^{θ=\infty} {\sqrt{\frac{θ^2}{ω^2}}  exp⁡(−\frac{θ^2}{2ω^2}) \ \sqrt{\frac{θ^2}{σ^2}} exp⁡(−\frac{θ^2}{2σ^2})dθ}$$

Changing variables to $ϕ=θ\sqrt{\frac{1}{2} (\frac{1}{σ^2} +\frac{1}{ω^2})}$, $dϕ=dθ\sqrt{\frac{1}{2} (\frac{1}{σ^2} +\frac{1}{ω^2})}$

$$Loss=\frac{1}{2σ^2 ω^2} \int_{ϕ=0}^{\infty} {\frac{ϕ^2}{\sqrt{\frac{1}{2} (\frac{1}{σ^2} +\frac{1}{ω^2})}} exp⁡(−ϕ^2)  \frac{dϕ}{\sqrt{\frac{1}{2} (\frac{1}{σ^2} +\frac{1}{ω^2})}}}$$

$$Loss=\frac{1}{2(σ^2+ω^2)} \int_{ϕ=0}^{\infty}{ϕ^2 exp⁡(−ϕ^2)dϕ}$$

This is now a standard indefinite integral 
$$Loss=\frac{\sqrt{π}}{8(σ^2+ω^2)}$$
 
This value seems like it could be $>1$ - we would expect beam width and pointing precision to be below mrads. But compare it to a link loss with no pointing error $$Loss(σ=0)=\frac{\sqrt{π}}{8ω^2}$$

Then, actually, we see that this link experiences EXTRA loss

$$\frac{Loss}{Loss(σ=0)}=\frac{ω^2}{(σ^2+ω^2)}$$

$$\frac{Loss}{Loss(σ=0)}<1 \ \ ∀σ,ω$$

This is the APT loss

A better way of putting this is…

$$Loss=\frac{\sqrt{π}}{8ω^2} \frac{A}{l^2} * \frac{ω^2}{σ^2+ω^2} = \ geometric \ loss \ ∗ \ APT \ loss$$

In this case, $APT \ Loss = \frac{ω^2}{σ^2+ω^2}$, which looks like...
![image](https://user-images.githubusercontent.com/107246677/204855892-6b9d83e5-2edb-43bf-8baa-663543ba63b3.png)
Which, as we would hope, has high loss when pointing jitter $\sigma$ is higher than beam width $\omega$, and low loss when pointing jitter $\sigma$ is smaller than beam width $\omega$.

## A flat-top beam.
Gaussian distributed beams are common for lasers. However, if a flat-top beam existed, it would have pointing loss similar to that of the receiver terminal, determined by the beam width $w$ of the uniformly distributed beam.

Therefore the appropriate loss calculation is
$$Loss=1−exp⁡(−\frac{w^2}{8σ^2})$$
