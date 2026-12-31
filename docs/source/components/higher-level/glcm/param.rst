.. _glcm-param:

Parameterization
================

The GLCM submodule is invoked by ``force-higher-level``. The parameter file
skeleton can be generated with:

.. code-block:: bash

   force-parameter /path/to/parameter_GLCM.prm GLCM

In addition to the common parameters of the higher-level processing
(directories, tiles, input features, masks, output options, parallelization),
the following submodule-specific parameters are available.

``GLCM_WINDOW``
   Edge length of the square moving window in pixels. Must be odd and >= 3.
   Larger windows give more pairs per window and thus more stable metrics,
   but smooth the texture over a larger area.

``GLCM_MIN``, ``GLCM_MAX``
   Lower and upper bound of the grey-level quantization range. Use the same
   units as the input features (e.g. reflectance scaled by 10000).
   ``GLCM_MAX`` must be greater than ``GLCM_MIN``.
   Choose the range such that it covers the bulk of the data: too wide a range
   puts all pixels of homogeneous areas into the same grey level, and the
   metrics will not differentiate within these areas.

``GLCM``
   Metrics to compute. Space-separated list. Valid values: DIS, HOM, CON, ENT,
   UNI, MEA, VAR, COR.

``GLCM_BASE``
   Basename of the output files.

.. literalinclude:: ../../../_static/parameter-files/parameter_GLCM.prm
   :language: bash