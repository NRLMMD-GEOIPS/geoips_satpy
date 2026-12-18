    # # # This source code is subject to the license referenced at
    # # # https://github.com/NRLMMD-GEOIPS.

geoips_satpy GeoIPS Plugin
==========================

The geoips_satpy package is a GeoIPS-compatible plugin, intended to be used within
the GeoIPS ecosystem.  Please see the
[GeoIPS Documentation](https://github.com/NRLMMD-GEOIPS/geoips#readme) for
more information on the GeoIPS plugin architecture and base infrastructure.

Package Overview
-----------------

The geoips_satpy plugin provides the capability for integrating satpy functionality
within GeoIPS.

System Requirements
---------------------

* geoips >= 2.0
* Test data repos contained in $GEOIPS_TESTDATA_DIR for tests to pass.

IF REQUIRED: Install base geoips package
------------------------------------------------------------
SKIP IF YOU HAVE ALREADY INSTALLED BASE GEOIPS ENVIRONMENT

If GeoIPS Base is not yet installed, follow the
[installation instructions](https://github.com/NRLMMD-GEOIPS/geoips#installation)
within the geoips source repo documentation:

Install geoips_satpy package
----------------------------
```bash

    # Ensure GeoIPS Python environment is enabled.

    # Clone and install geoips_satpy
    git clone https://github.com/NRLMMD-GEOIPS/geoips_satpy $GEOIPS_PACKAGES_DIR/geoips_satpy
    pip install -e $GEOIPS_PACKAGES_DIR/geoips_satpy
```

Test geoips_satpy installation
-----------------------------
```bash

    # Ensure GeoIPS Python environment is enabled.

    # This script will run ALL tests within this package
    cd $GEOIPS_PACKAGES_DIR/geoips_satpy
    pytest

    # Individual direct test calls, for reference
    $GEOIPS_PACKAGES_DIR/geoips_satpy/tests/scripts/<test_script_name>.sh
```
