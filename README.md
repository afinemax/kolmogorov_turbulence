# Kolmogorov turbulence in the interstellar medium

A tutorial on the turbulent cascade, Kolmogorov power spectra, and synthetic electron-density fluctuations. Work through [the notebook](kolmogorov_turbulence_tutorial_01.ipynb) to connect the theory to Fourier synthesis and animated slices through a three-dimensional random field.

## The turbulent cascade

Energy enters at the outer scale $L_0$, passes through the inertial range to smaller eddies, and dissipates near the inner scale $\ell_0$. We use angular spatial wavenumber $k=2\pi/\ell$, with cutoffs $q_0=2\pi/L_0$ and $q_i=2\pi/\ell_0$.

![Schematic turbulent cascade](out/turbulent_cascade.gif)

## From dimensional analysis to the power spectrum

The shell-integrated kinetic-energy spectrum describes energy per unit mass across wavenumbers:

$$
\frac{1}{2}\left\langle |\mathbf{v}|^2\right\rangle
=\int_0^\infty P(k)\,dk.
$$

In the inertial range, Kolmogorov's argument assumes that $P(k)$ depends only on the energy transfer rate per unit mass $\epsilon$ and the wavenumber $k$. Since $[\epsilon]=L^2T^{-3}$ and $[P]=L^3T^{-2}$, dimensional analysis gives

$$
P(k)=C_K\epsilon^{2/3}k^{-5/3}.
$$

For an isotropic field, integrating a three-dimensional spectral density over spherical shells gives $P(k)=4\pi k^2P_3(k)$. Thus $P_3(k)\propto k^{-11/3}$: the two slopes describe different integration measures.

The notebook applies this three-dimensional scaling to **electron-density fluctuations**, with inner and outer cutoffs. These are synthetic statistical fields with normalized display amplitudes; their density normalization is separate from the kinetic-energy spectrum above.

## What you will produce

**A density power spectrum:** the outer-scale turnover, the $k^{-11/3}$ inertial range, and the inner-scale cutoff.

![Three-dimensional density power spectrum](out/kolmogorov_spectrum.png)

**A seamless density loop:** a two-dimensional slice built from three-dimensional Fourier modes. Smaller structures evolve faster, while integer temporal harmonics make the animation periodic.

![Evolving density slice](out/ism_density_loop.gif)

**A statistical zoom:** a transition from the outer scale toward the inner scale, where small-scale fluctuations are suppressed. The box's physical width changes while the image resolution stays fixed; this is interpolation between related statistical fields, rather than a crop of one volume.

![Statistical zoom across spatial scales](out/ism_density_zoom.gif)

The optional Minecraft bonus uses the same field to generate a Nether portal texture and animated preview. Set `MAKE_MINECRAFT = False` to skip it.

## Run the tutorial

Install the dependencies in your Jupyter environment:

```bash
pip install numpy scipy matplotlib pillow tqdm ipython
```

Open `kolmogorov_turbulence_tutorial_01.ipynb` from the repository directory and run the cells in order. The default grid is 512³ Fourier modes; use `M = 128` for a quicker first run. Files are written to `out/`, which also supplies the figures linked here and in the notebook.

## Further reading

- Kolmogorov, A. N. (1941): [English translation](https://doi.org/10.1098/rspa.1991.0075).
- [Turbulence lecture slides hosted by PIMS](https://www.pims.math.ca/files/Hydro-Sverak-Lecture2.pdf).
- [Andrew Cumming's PHYS 643 notes](https://andrewcumming.github.io/phys643/).
