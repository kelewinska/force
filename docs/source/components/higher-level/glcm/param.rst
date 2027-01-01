.. _glcm-param:

Parameterization
================

A parameter file is mandatory for the GLCM submodule of FORCE HLPS.

The parameter file skeleton can be generated with:

.. code-block:: bash

   force-parameter /path/to/parameter_GLCM.prm GLCM

All parameters must be given, even if they are not used.
All parameters follow common tag-value notation.
Rudimentary checks are performed when using this file.

The following parameter descriptions are a print-out of ``force-parameter``, which can generate an empty parameter file skeleton.

.. include:: ../../../_static/parameter-files/parameter_GLCM.prm
  :code: shell
