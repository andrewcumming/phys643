# Exercises

## 1. Anisotropic currents

Consider a plasma with a constant magnetic field in the vertical direction, $\vec{B} = B_z \hat{z}$. An electric field is applied in the $x$-direction, $\vec{E}= E_x\hat{x}$. Calculate the current $\vec{J}$ that flows in response to the applied electric field.

What happens in the limits of small and large magnetic field?

We saw in Week 1 that the rate at which magnetic energy is dissipated is $\vec{J}\cdot\vec{E}$. Calculate the dissipation rate in this case at small and large magnetic field strength. Which component of the current dominates the dissipation in each case?

## 2. Dispersion measure

Consider a pulse of radio emission that travels from a neutron star at distance $d$ to Earth. Show that the intervening plasma causes a delay in the arrival of the pulse of
$$\Delta t\approx 4.15\ \mathrm{ms}\ \left({\mathrm{DM}\over \mathrm{pc\ cm^{-3}}}\right)\left({1\ \mathrm{GHz}\over \nu}\right)^2$$
where the **dispersion measure** is
$$\mathrm{DM} = \int_0^d d\ell\ n_e,$$
the electron density integrated along the line of sight.

Hint: use the group velocity from the cold plasma dispersion relation {eq}`eq:colddispersion`, neglect magnetic fields, and take the limit where $\omega\gg\omega_p$ (you can check whether this is a good approximation for the interstellar medium).

:::{seealso} Solution
:class: dropdown

From the notes, the group velocity in the plasma is given by
$$v_g = cn = c\left(1-{\omega_P^2\over \omega^2}\right)^{1/2},$$ so lower frequency waves travel more slowly. The travel time over the distance $d$ is given by
$$t = \int_0^d {d\ell\over v_g} = \int_0^d {d\ell\over c} \left(1-{\omega_P^2\over\omega^2}\right)^{-1/2}.$$ For typical values of the plasma frequency in the interstellar medium, we are in the limit where $\omega\gg\omega_P$, giving
$$t = {d\over c} + \int_0^d {d\ell\over c} {\omega_P^2\over 2\omega^2}.$$
The plasma frequency is given by
$$\omega_P^2 = {4\pi n_e e^2\over m_e}$$
so the extra time delay can be written
$$\Delta t =  \int_0^d {d\ell\over c} {1\over 2\omega^2} {4\pi n_e e^2\over m_e}$$
$$ = {e^2\over 2\pi m_e c} {1\over \nu^2} \int_0^d d\ell\ n_e.$$
Plugging in a value of $1\ \mathrm{pc\ cm^{-3}} = 3.086\times 10^{18}\ \mathrm{cm^{-2}}$ for the integral and $1\ \mathrm{GHz}$ for the frequency gives the prefactor of $4.15\ \mathrm{ms}$ given in the question. Note that the delay is $\propto 1/\nu^2$. 
:::


## 3. Rotation measure

Consider the propagation of radio waves in the magnetized interstellar medium, assuming $\omega\gg\omega_p$ and $\omega\gg \Omega_c$. Use the cold plasma dispersion relation {eq}`eq:dispersionb` to show that left-handed and right-handed waves travelling along the magnetic field have a difference in refractive index
$$\Delta n = n_+-n_-\approx  {\omega_P^2 \Omega_c\over \omega^3},$$
and therefore travel at different speeds.

Use this to show that a linearly-polarized wave that travels a distance $d$  will rotate its angle of polarization by an amount
$$\Delta \theta = {1\over 2}\int_0^d {d\ell\over c}{\Omega_c\omega_P^2\over \omega^2} = \mathrm{RM} \lambda^2,$$
where the quantity $\mathrm{RM}$ is known as the **rotation measure**, and $\Omega_c$ is the cyclotron frequency based on the line-of-sight magnetic field.


:::{seealso} Solution
:class: dropdown

The dispersion relation is
$$\omega^2 = c^2k^2 + {\omega_P^2\over 1\pm \Omega_c/\omega}$$
so that the phase speed $v_p$ of the wave is given by
$$v_p^2 = \left({\omega\over k}\right)^2 = c^2 + {\omega_P^2\over k^2}{1\over 1\pm \Omega_c/\omega}.$$
The refractive index is defined as $n = c/v_p$, giving
$$n^2 = {c^2\over v_p^2} = {1\over 1 + {\omega_P^2\over k^2c^2}(1\pm \Omega_c/\omega)^{-1}}$$
$$\approx {1\over 1 + {\omega_P^2\over k^2c^2}(1\mp \Omega_c/\omega)}$$
and therefore
$$n\approx 1 - {\omega_P^2\over 2k^2c^2}\left(1\mp {\Omega_c\over \omega}\right)\approx 1 - {\omega_P^2\over 2\omega^2}\left(1\mp {\Omega_c\over \omega}\right).$$
The two circular polarizations therefore have a difference in refractive index of
$$\Delta n = {\omega_P^2\Omega_c\over \omega^3},$$
as stated in the question.

The two polarizations travel at different speeds, so build up a relative phase difference
$$\Delta\phi = \int_0^d k d\ell\ {\Delta c\over c} = \int_0^d k d\ell\ {\Delta n}\approx  \int_0^d k d\ell\ {\omega_P^2\Omega_c\over\omega^3}\approx  \int_0^d {d\ell\over c}\ {\omega_P^2\Omega_c\over\omega^2}.$$

Consider a linearly polarized wave as being made up of two circularly-polarized waves exactly in phase, e.g. with amplitude
$$A = {1\over 2}(E_x + i E_y) + {1\over 2}(E_x - iE_y).$$
Now introduce a phase difference
$$A = {1\over 2}(E_x + i E_y)e^{i\Delta\phi/2} + {1\over 2}(E_x - iE_y)e^{-i\Delta\phi/2}$$
$$ = E_x \cos {\Delta\phi\over 2} + E_y\sin {\Delta\phi\over 2}.$$
The phase difference is equivalent to doing a rotation in the $x$-$y$ plane by angle $\Delta\theta = \Delta \phi/2$. Therefore we obtain the result stated in the question. Again we have a $1/\nu^2$ dependence, this time of the polarization angle.

:::



## 4. Estimate $\Omega\tau$ in astrophysical environments

Estimate $\Omega\tau$ for some different astrophysical environments, e.g. the solar wind, centre of the Sun, hot gas in a cluster of galaxies, interstellar medium. If you are not sure what magnetic field strength to take, you could calculate instead what magnetic field strength would be required for $\Omega\tau$ to exceed 1.

