.. _glcm:

Grey-Level Co-occurrence Matrix Metrics
=======================================

The Grey-Level Co-occurrence Matrix (GLCM) submodule computes second-order
texture metrics in a moving window. In contrast to the Texture Metrics
submodule (morphological filters), GLCM metrics describe how often pairs of
pixels with given grey levels occur next to each other.

For each pixel, a square window is placed around it. Within the window, all
pairs of directly neighbouring pixels are collected for four directions (0°,
45°, 90° and 135°), i.e. the two pixels of a pair are always one pixel apart.
Both pixels of a pair must lie inside the window, and nodata or masked pixels
are ignored. The window size therefore determines how many pixel pairs
contribute to the metrics, but not the distance between the pixels of a pair.
From these pairs, the co-occurrence matrix P(i,j) is built, and the metrics
are derived from it.

Pixel values are quantized to 32 grey levels before the matrix is built.
Quantization uses a fixed range, which is defined by the user (``GLCM_MIN`` and
``GLCM_MAX``) in the units in which the input features are stored. Values outside
of the range are assigned to the lowest or highest grey level.
The range is deliberately not derived from the data, which makes the results
comparable between tiles, chunks and dates.

**Metrics**

All metrics are given in grey-level units, i and j being the grey levels of the
pixel pairs.

* **DIS** (Dissimilarity): mean of \|i - j\|
* **HOM** (Homogeneity): mean of 1 / (1 + (i - j)²)
* **CON** (Contrast): mean of (i - j)²
* **ENT** (Entropy): -Σ P(i,j) · ln P(i,j)
* **UNI** (Uniformity / Angular Second Moment): Σ P(i,j)²
* **MEA** (Mean): average of the mean grey levels of the first and second pixel of the pairs
* **VAR** (Variance): average of the grey-level variances of the first and second pixel of the pairs
* **COR** (Correlation): Σ (i - μx)(j - μy) · P(i,j) / (σx · σy)

If all grey levels in a window are identical, the variance is zero and the
correlation is undefined. COR is then set to nodata.

.. note::

   Texture at the border of a processing chunk is computed from the pixels that
   are available within the chunk.

**Citation**

Please cite Haralick et al. (1973) when using this submodule.

   Haralick, R. M., Shanmugam, K., & Dinstein, I. (1973). Textural features for
   image classification. *IEEE Transactions on Systems, Man, and Cybernetics*,
   SMC-3(6), 610-621.

.. toctree::
   :maxdepth: 2

   Parameterization <param.rst>
   Output Format <format.rst>