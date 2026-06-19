### Install the utility on third machine or bastion host:

**Development mode**
1. Clone the repo and run `python3 -m pip install --editable .` .
2. Check if the command `cmlutil` is running or not.
3. By installing the CLI in editable mode, any changes done to the source code would reflect in real-time without the need for re-installing again.

**For production**
1. To install from `main` branch:
```
python3 -m pip install git+https://github.com/cloudera/cmlutils@main
```
2. Or from a feature or release branch:
```
python3 -m pip install git+https://github.com/cloudera/cmlutils@<branch-name>
```

### Pre-Migration Step/s

* Please carefully go through [Legacy Engine Migration](https://github.com/cloudera/cmlutils/wiki/Legacy-engine-migration)

### Pre-Export Validations

* Check if user exists and is authorised to migrate the project
* Rsync Custom Runtime is available in Source Runtime Catalog
* Check if the Intermediate/Bastion machine has sufficient disk space available to download the project.

### Export steps:
* Create `export-config.ini` file inside `<home-dir>/.cmlutils` directory. Inside the `export-config.ini` file, create a section for each project, where you can include project-specific configurations. For common configurations shared across projects, place them in the DEFAULT section.
* Example export-config.ini file:
```ini
[DEFAULT]
url=<Source-Workspace-url>
output_dir=~/Documents/temp_dir
ca_path=~/Documents/custom-ca-source.pem
username=user-default
apiv1_key=default-dummy-key

[Project-A]
username=user-1
apiv1_key=user1-api-key

[Project-B]
username=user-2
apiv1_key=user-2-api-key

[Project-C] ; Uses [DEFAULT] configuration as it doesn't have specific configuration

[Project-D owned by another user]
owner_username=<project-owner-username> ; optional. Required only when the workbench project is owned by someone else (user or team) other than the cmlutil user.

[Project-E with insecure connection]
skip_tls_verification=true ; optional. Set to true to skip TLS certificate verification for untrusted/self-signed certificates.
```
> Configuration used:
> 1. **username**: Username of the user who is migrating the project (the cmlutil user). (Mandatory)
> 2. **url**: Source workspace URL. (Mandatory)
> 3. **apiv1_key**: Source API v1/Legacy API key. (Mandatory)
> 4. **output_dir**: Temporary directory on the local machine where the project data/metadata would be stored. (Mandatory)
> 5. **ca_path**: Path to a CA (Certifying Authority) bundle to use, in case python is not able to pick up CA from the system and SSL certificate verification fails. Issue is generally seen with MacOS. (Optional)
> 6. **owner_username**: Username of the actual project owner (if different from the cmlutil user). Use this when migrating projects owned by other users or teams. The cmlutil user must have write access to the project. The original owner information is preserved and will be restored during import if the user exists in the destination workspace. (Optional)
> 7. **skip_tls_verification**: Set to `true` to skip TLS/SSL certificate verification. Useful for workspaces with self-signed or untrusted certificates. Can be set globally in DEFAULT section or per-project. (Optional)

* If you wish to skip certain files or directories during export, create `.exportignore` file at the root of Source project (i.e. /home/cdsw). The `.exportignore` file follows the same semantics as that of `.gitgnore`.

* To export the project run the following command:
```
cmlutil project export -p "Project-A" 
or
cmlutil project export -p "Project-C"
```
Note: Project-name above should match one of the section names in the export-config.ini file.

* Folder with the project name will be created inside the output directory `(~/Documents/temp_dir)`. If the project folder already exists, then the data will be overwritten.
* All the project files, artifacts and logs corresponding to the project will be downloaded in the project folder.
* Export metrics JSON will be created that will have info related to the exported project

### Pre-Import Validations

* Check if user exists and is authorised to migrate the project
* Rsync Custom Runtime is available in Target Runtime Catalog
* Check if local output directory and project metadata file exists on the Intermediate/Bastion machine.


### Import Steps:
* Create `import-config.ini` file inside `<home-dir>/.cmlutils` directory. Inside the `import-config.ini` file, create a section for each project, where you can include project-specific configurations. For common configurations shared across projects, place them in the DEFAULT section.

Example file:

```ini
[DEFAULT]
url=<Destination-Workspace-url>
output_dir=~/Documents/temp_dir
ca_path=~/Documents/custom-ca-target.pem
username=user-default
apiv1_key=user-default-dummy-key

[Project-A]
username=user-1
apiv1_key=user-1-api-key

[Project-B]
username=user-2
apiv1_key=user-2-api-key

[Project-C] ; Uses [DEFAULT] configuration as it doesn't have specific configuration

[Project-D with insecure connection]
skip_tls_verification=true ; optional. Set to true to skip TLS certificate verification for untrusted/self-signed certificates.
```
> Configuration used:
> 1. **username**: Username of the user who is migrating the project. (Mandatory)
> 2. **url**: Target workspace URL. (Mandatory)
> 3. **apiv1_key**: Target API v1/Legacy API key. (Mandatory)
> 4. **output_dir**: Temporary directory on the local machine from where the project will be uploaded. (Mandatory)
> 5. **ca_path**: Path to a CA (Certifying Authority) bundle to use, in case python is not able to pick up CA from the system and SSL certificate verification fails. Issue is generally seen with MacOS. (Optional)
> 6. **skip_tls_verification**: Set to `true` to skip TLS/SSL certificate verification. Useful for workspaces with self-signed or untrusted certificates. Can be set globally in DEFAULT section or per-project. (Optional)
>
> **Note on Ownership Transfer**: During import, if the project was originally owned by a different user (as recorded during export), the tool will attempt to transfer ownership to that user in the destination workspace. If the original owner doesn't exist in the destination workspace, the tool will log a message and the project will remain owned by the cmlutil user.

* If you encounter read-only file system errors during import (e.g., for `.snapshot` directories), create `.importignore` file in `<project-name>/project-data/` directory and add problematic paths. The `.importignore` file follows the same semantics as that of `.gitgnore`.

* To import the project run the following command:
```
cmlutil project import -p "Project-A" 
or
cmlutil project import -p "Project-B"
```
Note: Project-name above should match one of the section names in the import-config.ini file.

* The project will be created in the destination workspace if it does not exist already.
* Import metrics JSON will be created that will have info related to the imported project


### Import with Validation

* To import a project and initiate validation, execute the following commands:
```
cmlutil project import -p "Project-A" -v 
or
cmlutil project import -p "Project-B" --verify
```
This command initiates a session in the source and validates the following aspects:
1. Consistency of project files between the source and local directories.
1. Consistency of project files between the local directory and the destination.
1. Consistency in the count of Jobs, Models, and Applications between the source and destination.
1. Consistency in the metadata of Jobs, Models, and Applications between the source and destination.

These validations ensure the integrity and accuracy of the project import process.
### Enhanced Logging and Verbose Mode
CMLutils supports enhanced logging with a `--verbose` flag to provide detailed visibility into API calls, file transfers, and migration operations.

### Usage
Add the `--verbose` flag to any project command to enable detailed logging:
```
# Export with verbose logging
cmlutil project export --project_name my_project --verbose

# Import with verbose logging  
cmlutil project import --project_name my_project --verbose

# Import with verification and verbose logging
cmlutil project import --project_name my_project --verify --verbose

# Validate migration with verbose logging
cmlutil project validate-migration --project_name my_project --verbose
```
### Logging Levels
**Normal Mode (default):**
* INFO level logging
* Basic operation status and progress
* Error messages and warnings
* Success/failure notifications

**Verbose Mode (--verbose flag):**
* DEBUG level logging (includes all normal mode logging)
* API Call Details: HTTP method, URL, request/response bodies, timing
* File Transfer Details: Source/destination paths, rsync commands, retry attempts
* Migration Progress: Model/job/application creation steps, runtime selection logic
* Performance Metrics: Operation timing and API response times
### What Verbose Mode Shows

**API Call Logging**
```
18/05/2026 18:07:24 - DEBUG - QEAS CDV Test project - Verbose mode enabled - additional API call details will be logged
18/05/2026 18:07:24 - INFO - QEAS CDV Test project - Endpoint: /api/v1/users/admin/projects-summary?    all=true&scope=all&context=admin&sortColumn=updated_at&projectName=QEAS CDV Test project&limit=30&offset=0
```

**File Transfer Logging**

```
18/05/2026 18:08:18 - INFO - QEAS CDV Test project - Transfering files over ssh from sshport 51771
18/05/2026 18:08:18 - DEBUG - QEAS CDV Test project - Transfer details - Source: cdsw@localhost:/home/cdsw/, Destination: /Users/sarmistha.mohanty/Documents/cmlutils-final/cmlutils-logs/QEAS CDV Test project/project-data, SSH Port: 51771
18/05/2026 18:08:18 - DEBUG - QEAS CDV Test project - Using exclude file: /Users/sarmistha.mohanty/Documents/cmlutils-final/cmlutils-logs/QEAS CDV Test project/.exportignore
18/05/2026 18:08:18 - DEBUG - QEAS CDV Test project - Retry limit set to: 3
18/05/2026 18:08:18 - INFO - QEAS CDV Test project - Exclude file path is provided for file transfer
Transfer starting: 566 files
```

**Migration Progress**

```
18/05/2026 18:09:57 - INFO - QEAS CDV Test project - Successfully restored visibility of project QEAS CDV Test project to private
✔ Import of Project QEAS CDV Test project Successful
```