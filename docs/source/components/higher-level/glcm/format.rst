.. _txt-format:

Output Format
=============

Data organization
^^^^^^^^^^^^^^^^^

The data are organized in a gridded data structure, i.e. data cubes.
The tiles manifest as directories in the file system, and the images are stored within.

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

The basename of the output files can be defined in the parameter-file. The basename will be appended by Module ID, product ID, and the file extension.
Output files are named ``BASE_HL_GLCM_PRODUCT.EXT``, e.g.
``myresult_HL_GLCM_COR.tif``.

* ``BASE``: basename given with ``GLCM_BASE``
* ``HL``: higher-level processing
* ``GLCM``: submodule
* ``PRODUCT``: product type, see below
* ``EXT``: file extension

Product type
^^^^^^^^^^^^

One file is written per metric. Each input feature is stored as one band of the
file, named after the input file and band. All products are 16-bit signed
integers. Floating point values are multiplied by a scaling factor, so that
they can be stored as integers. Divide by the factor to obtain the grey-level
units. The nodata value is -9999.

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

The metrics are given in grey levels (0 - 31). Mean and variance can be
converted to units of the input by using the quantization range:
``min + (MEA/100 + 0.5) * (max - min) / 32``.

* Texture Metrics

  There will be one TXT output file for each metric with as many bands as there are features (in the same order).
  Currently available metrics are dilation, erosion, opening, closing, gradient, blackhat and tophat.
