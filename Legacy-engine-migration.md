 ### Legacy engine to runtime migration
The legacy engine is transitioned to an ML runtime based on the table below.

| Legacy Engine | ML Runtime |
| --- | --- |
| python3 | ml-runtime-workbench-python3.9-standard:2023.05.2-b7 |
| python2 | ml-runtime-workbench-python3.9-standard:2023.05.2-b7 |
| r | ml-runtime-workbench-r4.1-standard:2023.05.2-b7 |
| scala | ml-runtime-workbench-scala2.11-standard:2023.05.2-b7 |

The mapping can be found in the `cmlutils/constants.py` file, and if you want to make changes to it, you can either modify the constants.py file directly or modify the `runtime_identifier` entry in the metadata files generated after using the export command.

### Legacy engine to engine migration
Projects using the legacy engine can be migrated to engine based projects by removing the legacy engine to ML runtime mapping in the `cmlutils/constants.py` file. The LEGACY_ENGINE_MAP in constants.py file should be an empty map for this.