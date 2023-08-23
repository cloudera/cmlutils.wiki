 ### Legacy engine to runtime migration

Legacy engine to runtime migration helps to migrate the ML workloads from legacy engines (to be deprecated) to ml runtimes. Below mentioned are the details for smooth migration

1. #### Pre-Requisite 

`<home-directory>/.cmlutils/import-config.ini` is mandatory to populate the engine to runtime mapping. Please refer [this](https://github.com/cloudera/cmlutils/wiki/Steps-for-project-migration#import-steps)

2. #### Steps to populate legacy engine to runtime mapping


* Run the command 
  > * ``cmlutil helpers populate_engine_runtimes_mapping`` to populate the mapping
  > * Above command creates  `<home-directory>/.cmlutils/legacy_engine_runtime_constants.json`. Please make sure the tool is having necessary write permissions to create/update the file in the `<home-directory>/.cmlutils/` folder.

* Run the export command
  > * Export command automatically picks up the available `<home-directory>/.cmlutils/legacy_engine_runtime_constants.json` and prepares the metadata accordingly.
  > * `cmlutil project export -p <project-name>` is the command in the discussion
* Run the import command
  > * Now running the import command will make sure ML Workloads with legacy engines are automatically migrated to runtimes.
  > * `cmlutil project import -p <project-name>` is the command in the discussion

3. #### A Sample `<home-directory>/.cmlutils/legacy_engine_runtime_constants.json` looks as below

| Legacy Engine | ML Runtime |
| --- | --- |
| python3 | ml-runtime-workbench-python3.9-standard:2023.05.2-b7 |
| python2 | ml-runtime-workbench-python3.9-standard:2023.05.2-b7 |
| r | ml-runtime-workbench-r4.1-standard:2023.05.2-b7 |
| scala | ml-runtime-workbench-scala2.11-standard:2023.05.2-b7 |

4. #### Modifying contents of the mapping
The mapping in the `<home-directory>/.cmlutils/legacy_engine_runtime_constants.json` file can be edited to customise the runtimes mapping as required.


### Legacy engine to engine migration
Projects using the legacy engine can be migrated to engine based projects by follwing below process

1. Create an empty `<home-directory>/.cmlutils/legacy_engine_runtime_constants.json` i.e contents of the json should be `{}`
2. Run the export command
3. Run the import command