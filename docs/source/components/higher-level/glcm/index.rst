.. _glcm:

Grey-Level Co-occurrence Matrix Metrics
=======================================

The Grey-Level Co-occurrence Matrix (GLCM) submodule computes second-order texture metrics that describe how often pairs of pixels with given grey levels occur next to each other within a moving window.

For each pixel, a square window is placed around it and all pairs of directly neighbouring pixels within it are collected for four directions (0°, 45°, 90° and 135°), which results in a tally of all present co-occurrence variants. Nodata or masked pixels are ignored. The window size controls how many pixel pairs contribute to the metrics, with the distance always being one pixel. From the resulting co-occurrence matrix P(i,j) all GLCM metrics are derived.

The current implementation quantized all pixel values to 32 grey levels before the matrix is built. Quantization uses a fixed range, which is defined by the user in the parameter file through ``GLCM_MIN`` and ``GLCM_MAX``. Both thresholds need to be defined in the units of the input data. Values outside of the declared range are assigned to the lowest or highest grey level, respectively. The range is not derived from the data to allow for consistent and comparable results across tiles. 

**Metrics**

All metrics are given in grey-level units, i and j being the grey levels of the pixel pairs.

* **DIS** - Dissimilarity
* **HOM** - Homogeneity
* **CON** - Contrast
* **ENT** - Entropy
* **UNI** - Uniformity / Angular Second Moment
* **MEA** - Mean (average of the mean grey levels of the first and second pixel of the pairs)
* **VAR** - Variance (average of the grey-level variances of the first and second pixel of the pairs)
* **COR** - Correlation (correlation between gray levels between first and second pixel of all the pairs)

If all grey levels in a window are identical, the variance is zero and the correlation is undefined. COR is then set to nodata.


**Citation**

Please cite Haralick et al. (1973) when using this submodule.

   Haralick, R. M., Shanmugam, K., & Dinstein, I. (1973). Textural features for image classification. IEEE Transactions on Systems, Man, and Cybernetics*, SMC-3(6), 610-621.

.. toctree::
   :maxdepth: 2

   Parameterization <param.rst>
   Output Format <format.rst>