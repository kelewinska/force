.. _txt-format:

Output Format
=============

Data organization
^^^^^^^^^^^^^^^^^

The data follow the native FORCE gridded data structure, i.e. data cubes. The tiles manifest as directories in the file system, and the images are stored within.

.. seealso:: 

  Check out this `tutorial <https://davidfrantz.github.io/tutorials/force-datacube/datacube/>`_, which explains what a datacube is, how it is parameterized, how you can find a POI, how to visualize the tiling grid, and how to conveniently display cubed data.


Data Cube definition
^^^^^^^^^^^^^^^^^^^^

The spatial data cube definition is appended to each data cube, i.e. to each directory containing tiled datasets, see :ref:`datacube-def`.


File format
^^^^^^^^^^^

Refer to :ref:`hl-format` for details on the file format and metadata.


Naming convention
^^^^^^^^^^^^^^^^^

The basename of the output files can be defined in the parameter-file. The basename will be appended by Module ID, product ID, and the file extension. Output files are named ``BASE_HL_GLCM_PRODUCT.EXT``, e.g. ``NIR_1982-2000_HL_GLCM_COR.tif``.

* ``BASE``: basename given with ``GLCM_BASE``
* ``HL``: higher-level processing
* ``GLCM``: submodule
* ``PRODUCT``: product type, see below
* ``EXT``: file extension

Product type
^^^^^^^^^^^^

For each metric one file is outputted. If more than one input band is passed with ``INPUT_FEATURE`` the results are appended with band names reflecting the input file and band. All results are stored as 16-bit signed integers. To allow for a straightforward conversion, the following scaling factors are used, which further determine the valid range of results for each metrics. 

======== ======================== ============== ==========================
Product  Metric                   Scaling factor Range of stored values
======== ======================== ============== ==========================
DIS      Dissimilarity            100            0 - 3100
HOM      Homogeneity              10000          0 - 10000
CON      Contrast                 10             0 - 9610
ENT      Entropy                  1000           0 - 6931
UNI      Uniformity               10000          0 - 10000
MEA      Mean                     100            0 - 3100
VAR      Variance                 100            0 - 24025
COR      Correlation              10000          -10000 - 10000
======== ======================== ============== ==========================

Since the metrics are given in grey levels (0 - 31), GLCM mean and variance can be converted back to units of the input with:
``min + (MEA/100 + 0.5) * (max - min) / 32``.

