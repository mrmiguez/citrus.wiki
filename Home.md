# citrus wiki

## Files & purpose

* `citrus.py` - defines the transformation scenarios
* `citrus-run.py` - runs the citrus utility
* `citrus_config.py` - configuration settings
* `assets/` - additional services for thumbnails and reconciliation functions

## Configuring citrus

The transformation and plugin services to be run are defined in the citrus_config.py file.

`CONFIG_DICT` is the list of expected repox exports and requisite mappings
  Keys are shortened forms of repox export directories.  
    They will be expanded by citrus-run using glob.glob(key*), so full names aren't required.
    They should be relatively descriptive to avoid collision with other sets.
  
  Values are tuples storing various run settings.  
  1. metadata prefix--Currently only 'dc', 'qdc', and 'mods' are supported.
  2. dictionary of thumbnail service values
  3. aggregation.dataProvider
  4. aggregation.intermediateProvider

`REPOX_EXPORT_DIR` is the path to the exported metadata. A default path is assigned when a repox data set is created (typically /repox/export). This path can be changed when data sets are exported manually.

`OUTPUT_DIR` is the directory where the JSON-LD will be written.

`PRETTY_PRINT` Pretty print resulting JSON-LD? Setting this to `False` can reduce the size of the resulting document by up to a third. `True` is preferred only for non-production tasks (debugging and testing).

`PROVIDER`

## citrus transformation methods

* [FlaLD_MODS](https://github.com/mrmiguez/citrus/wiki/FlaLD_MODS)
* [FlaLD_QDC](https://github.com/mrmiguez/citrus/wiki/FlaLD_QDC)
* [FlaLD_DC](https://github.com/mrmiguez/citrus/wiki/FlaLD_DC)

## Error logging

## Plug-in services

* [`tgn_db`](https://github.com/mrmiguez/citrus/wiki/tgn_db)
* [`thumbnail`](https://github.com/mrmiguez/citrus/wiki/thumbnail)