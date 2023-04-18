Welcome to the MultiScaleFEM.jl wiki!

This wiki contains details about the implementation of the multiscale method for different problems. This work is a part of my time as a postdoc at Umeå University, Sweden. I am attempting to make these notes as I learn the method and implement them from scratch. Multiscale methods are a class of numerical methods used to solve problems arising in Heterogeneous media. What does that mean? Consider the standard steady state equation 

$$
\begin{align}
  -\nabla\cdot(A_\epsilon(x,y)\, \nabla u(x,y)) &= f(x,y), \quad (x,y) \in \Omega,\\
  u &= 0, \quad x \in \partial \Omega
\end{align}
$$

Here the function $A_\epsilon(x,y)$ varies rapidly in space, and makes the problem difficult to solve using traditional methods. Multiscale methods aim to incorporate the oscillations in the material properties into the bases functions which then results in a smaller system which is usually easier to solve. If you are from the scientific computing community, its a fairly standard study with the method applied to different problems to study the convergence rates etc. I will simply add the 1d and 2d material you see on the repository's README.md here and then attempt to slowly populate the wiki. Right now, it contains all that I have on 1D and 2D Higher Order Multiscale Methods along with a small section on Localized Orthognal Decomposition Method.

# Table of Contents

- [Higher Order Multiscale Methods in 1D](HOMM1D/1d_ms_method.md#higher-order-multiScale-method)
  - [Introduction](HOMM1D/1d_ms_method.md#introduction)
  - [Higher order multiscale method](HOMM1D/1d_ms_method.md#higher-order-multiscale-method)
    * [Poisson equation in 1D](HOMM1D/1d_ms_method.md#poisson-equation-in-1d)
    * [Heat equation in 1D](HOMM1D/1d_ms_method.md#heat-equation-in-1d)
    * [Wave equation in 1D](HOMM1D/1d_ms_method.md#wave-equation-in-1d)
    * [Rate of convergence of the multiscale method](HOMM1D/1d_ms_method.md#rate-of-convergence-of-the-multiscale-method)
      + [Poisson Equation](HOMM1D/1d_ms_method.md#poisson-equation)
        - [Smooth Diffusion Coefficients](HOMM1D/1d_ms_method.md#smooth-diffusion-coefficients)
        - [Oscillatory and Random Diffusion Coefficients](HOMM1D/1d_ms_method.md#oscillatory-and-random-diffusion-coefficients)
      + [Time dependent problems](HOMM1D/1d_ms_method.md#time-dependent-problems)
        - [Heat equation](HOMM1D/1d_ms_method.md#heat-equation)
          * [Smooth and Oscillatory Diffusion coefficient](HOMM1D/1d_ms_method.md#smooth-and-oscillatory-diffusion-coefficient)
          * [Random diffusion coefficient](HOMM1D/1d_ms_method.md#random-diffusion-coefficient)
        - [Wave Equation](HOMM1D/1d_ms_method.md#wave-equation)
          * [Constant wave speed](HOMM1D/1d_ms_method.md#constant-wave-speed)
          * [Smooth and varying wave speed](HOMM1D/1d_ms_method.md#smooth-and-varying-wave-speed)
          * [Oscillatory wave-speed without well-prepared data](HOMM1D/1d_ms_method.md#oscillatory-wave-speed-with-not-well-prepared-data)
          * [Oscillatory wave-speed with well-prepared data](HOMM1D/1d_ms_method.md#oscillatory-wave-speed-with-well-prepared-data)
          * [Highly-oscillatory wave-speed with well-prepared data](HOMM1D/1d_ms_method.md#highly-oscillatory-wave-speed-with-well-prepared-data)
          * [Highly-oscillatory wave-speed with well-prepared data solved for large final time](HOMM1D/1d_ms_method.md#highly-oscillatory-wave-speed-with-well-prepared-data-solved-for-large-final-time)
          * [Random oscillatory wave-speed](HOMM1D/1d_ms_method.md#random-oscillatory-wave-speed)
          * [Random oscillatory wave-speed solved for large final time](HOMM1D/1d_ms_method.md#random-oscillatory-wave-speed-solved-for-large-final-time)  

- [Localized Orthogonal Decomposition Method in 1D](LOD1D/lod1d.md)

- [Implementation of the Higher Order Multiscale Method in two dimensions](HOMM2D/2d_ms_method.md#implementation-of-the-higher-order-multiscale-method-in-two-dimensions)
    * [The Coarse-To-Fine map](HOMM2D/2d_ms_method.md#the-coarse-to-fine-map)
    * [Patch information](HOMM2D/2d_ms_method.md#patch-information)

# References

- Målqvist, A. and Peterseim, D., 2020. Numerical homogenization by localized orthogonal decomposition. Society for Industrial and Applied Mathematics. 
- Maier, R., 2021. A high-order approach to elliptic multiscale problems with general unstructured coefficients. SIAM Journal on Numerical Analysis, 59(2), pp.1067-1089.
- Abdulle, A. and Henning, P., 2017. Localized orthogonal decomposition method for the wave equation with a continuum of scales. Mathematics of Computation, 86(304), pp.549-587.