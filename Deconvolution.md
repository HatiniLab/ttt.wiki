The purpose of the image deconvolution module is to correct the blur and remove the noise of the input time lapse. Pinhole PSF and Poisson Blur process need to be reverted. Iterative algorithms are employed to obtain estimates of an ideal image. We use the itk Deconvolution Framework in ITK to restore input time lapse.

We use the PSF functions with [PSF Generator](http://bigwww.epfl.ch/algorithms/psfgenerator/) Module. Otherwise noticed, the images we employ have been collected with an ZEISS LSM 510 microscope with lens 43x or 60x

== Deconvolution==
