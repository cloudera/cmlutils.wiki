### Install the utility on third machine or bastion host:
1. To install from `main` branch:
```
python3 -m pip install git+https://github.com/cloudera/cmlutils@main
```
2. Or from a feature or release branch:
```
python3 -m pip install git+https://github.com/cloudera/cmlutils@<branch-name>
```

### Export steps:
* Create `export-config.ini` file inside `<home-dir>/.cmlutils` directory. Inside the `export-config.ini` file, create a section for each project, where you can include project-specific configurations. For common configurations shared across projects, place them in the DEFAULT section.
* Example export-config.ini file:
```
[DEFAULT]
url=<Source-Workspace-url>
output_dir=~/Documents/temp_dir
ca_path=~/Documents/custom-ca-source.pem

[Project-A]
username=user-1
apiv1_key=umxma76ilel6pgm36zacrx2bywakflvz

[Project-B]
username=user-2
apiv1_key=fmxma76ilel6pgm36zacrx2bywaklopq
```
Configuration used:
- username: username of the user who is migrating the project. (Mandatory)
- url: Source workspace URL (Mandatory)
- apiv1_key: Source API v1/Legacy API key (Mandatory)
- output_dir: temporary directory on the local machine where the project data/metadata would be stored. (Mandatory)
- ca_path: path to a CA (Certifying Authority) bundle to use, in case python is not able to pick up CA from the system and ssl certificate verification fails. Issue is generally seen with MacOS. (Optional)

* If you wish to skip certain files or directories during export, create `.exportignore` file at the root of CDSW project (i.e. /home/cdsw). The `.exportignore` file follows the same semantics as that of `.gitgnore`.

* To export the project run the following command:
```
cmlutil project export -p "Project-A" 
or
cmlutil project export -p "Project-B"
```
Note: Project-name above should match one of the section names in the export-config.ini file.

* Folder with the project name will be created inside the output directory `(~/Documents/temp_dir)`. If the project folder already exists, then the data will be overwritten.
* All the project files, artifacts and logs corresponding to the project will be downloaded in the project folder.
