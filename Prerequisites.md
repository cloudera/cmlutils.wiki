### A third machine (user laptop/Bastion host) should have following configurations:
* Unix like system (MacOS or Linux)
* Connectivity to both Source and Target.
* [Rsync](https://rsync.samba.org/) should be installed.
* Python version >=3.10.
* Sufficient disk space to hold project contents. For stronger security, the disk and/or file system should be encrypted.
* Set up custom CA certificates if required ([Check Troubleshooting Section](./Troubleshooting))

### Migration prerequisites:
* Create a CML Workspace on the Target with the configuration similar to Source Workspace.
  > To Create Workspace on Public Cloud (AWS) : https://docs.cloudera.com/machine-learning/cloud/workspaces/topics/ml-provision-workspaces.html

  > To Create Workspace on Private Cloud : https://docs.cloudera.com/machine-learning/1.5.1/workspaces-privatecloud/topics/ml-pvc-provision-ml-workspace.html

* All the users/roles/groups should be created on target workspace before starting the migration. For more details check the [FAQs section](https://github.com/cloudera/cmlutils/wiki/FAQs#q-how-to-create-usersrolesgroups). 
* All the teams should be created on target workspace before migration. It is expected that the admin will have prior information of the teams from the source workspace. To create teams, refer [this](https://docs.cloudera.com/machine-learning/cloud/user-accounts/topics/ml-creating-a-team.html). Migration of project created under team context is supported.
* All the custom runtimes should be configured on target workspace prior to running project migration. To Create a new custom runtime refer [here](https://docs.cloudera.com/machine-learning/cloud/runtimes/topics/ml-creating-a-customized-runtimes-image.html) and to add custom runtimes to catalog refer [here](https://docs.cloudera.com/machine-learning/cloud/runtimes/topics/ml-registering-customized-runtimes.html).
* The user migrating the project should be an Admin/Owner/Collaborator of the project. Please note that the user migrating the project will become the owner of the project in the target CML workspace. After migration, to change ownership of the project check the [FAQs section](https://github.com/cloudera/cmlutils/wiki/FAQs#q-how-to-change-ownership-of-the-project).
* The models/jobs/applications are created in a paused or stopped state in the destination workspace. It is recommended to halt all jobs/applications at the Source before migration to prevent any data corruption.
* The workspace-level settings found under the "Site Administration" tab will not be migrated through the utility. Administrators will need to manually configure these settings in the Target workspace.
  
  1. User quota and custom quota settings.
  2. Runtime settings (Resource profile, Environment variables).
  3. [Runtime addons ](https://docs.cloudera.com/machine-learning/cloud/runtimes/topics/ml-using-runtimes-addons.html)are now supported in CML instead of the [host mount](https://docs.cloudera.com/cdsw/1.9.2/engine-dependencies/topics/cdsw-mounting-additional-dependencies-from-the-host.html) feature of CDSW. (Applicable only if Source is CDSW)
  4. Security settings (Authentication settings - local, LDAP, SAML, Kerberos configuration.)
  5. General settings (SMTP settings)


### Follow the steps below in both the source and target workspaces:
* Please make sure that you have rsync enabled runtime image (cloudera/ml-runtime-workbench-python3.9-standard-rsync) added to your CML workspace runtime catalog. The image is hosted on [DockerHub](https://hub.docker.com/r/cloudera/ml-runtime-workbench-python3.9-standard-rsync). If the rsync image is not readily accessible, it can be created from Dockerfile hosted [here](https://github.com/cloudera/community-ml-runtimes/blob/d8b834752e3dc37080ba49a0f42be07526deed28/workbench-rsync/Dockerfile) and hosted in any registry. If not, please ask your workspace admin to do that for you.
* Please make sure that your default ssh public key is added under your user settings. If not, please add them in User Settings->Remote Editing->SSH public keys for session access. The default ssh public key should be available on your machine at `~/.ssh/\<something\>.pub`. The SSH public key must be uploaded to both source and target workspaces.
* If a ssh key pair doesn't already exist in your system, please create one. It is recommended to avoid setting a passphrase for the ssh key because there are multiple instances in which ssh connection is established. If a passphrase is set, automation using the utility would be tedious.
* The Legacy API key must be available and noted down with you. You will need this API key during migration. To generate a new key, head over to User Settings->API Keys->Legacy API key.
