#### Q: I do not want to migrate all project data into new CML workspaces. How do I ignore/skip certain files and directories?

**A**: The CLI tool recognises a file named `.exportignore` in which you can specify the files/directories either in full or through patterns. You would have to create this file at the root of the CDSW/CML project (i.e., /home/cdsw) before running the export sub-command. The `.exportignore` file follows the same semantics as that of [.gitgnore](https://git-scm.com/docs/gitignore).

#### Q: I'm getting "Read-only file system" errors during import. How do I fix this?

**A**: If you encounter read-only file system errors (commonly for `.snapshot` directories), you can create a `.importignore` file in the `<project-name>/project-data/` directory. Add the problematic paths to this file and re-run the import command. The `.importignore` file follows the same semantics as that of [.gitgnore](https://git-scm.com/docs/gitignore).


#### Q: How to fix the error "REMOTE HOST IDENTIFICATION HAS CHANGED!" or "HOST KEY VERIFICATION FAILED"?

**A**: Remove the host key entry from the file `.ssh/known_hosts` using command `ssh-keygen -R server-hostname-or-IP`. For ex: `ssh-keygen -R '[localhost]:5104'`


#### Q: How to fix the error "SSL: CERTIFICATE_VERIFY_FAILED"?

**A**: To resolve this error, you need to create a bundle of all root or intermediate Certification Authorities (CAs) in .pem format. Save this bundle file and provide its path (ca_path)  inside the `export/import-config.ini` file. This will ensure that Python can locate the trusted certificate and prevent the error from occurring.


#### Q: How to fix the error “configparser.NoSectionError: No section: ‘sample_project’” ?

**A**: It means the utility cannot find a section for the “sample_project” inside `export-config.ini` or `import-config.ini` file. Add the section in the above files, section name is same as project name.

#### Q: How to create users/roles/groups?

**A**: Steps to create users/roles/groups:
1. In the Cloudera Management Console, click on 'User Management' and utilize the 'Upload Users' link in the action menu to create users in the control plane.
<img width="1459" alt="Screenshot 2023-08-22 at 5 52 19 PM" src="https://github.com/cloudera/cmlutils/assets/15104580/9399cfa4-c515-4491-b4e6-9b985d759fc9">

2. Select 'Groups' and click the 'Create Group' button to generate groups within the control plane. For more information on user management visit [link](https://docs.cloudera.com/management-console/cloud/user-management/topics/mc-managing-user-access.html).
3. You can add users to the groups and assign roles at the group level. The MLAdmin or MLUser roles are necessary to access CML services. For more details on CML specific roles visit [link](https://docs.cloudera.com/machine-learning/cloud/workspaces/topics/ml-workspaces-grant-user-access.html).
4. The above process will sync users to the CDP control plane. To sync users from the control plane to the CML workspace, click on the `Run Sync Now` button under the `Site Administration -> Users` tab.
5. Validate all settings are migrated for the user to target CML workspace - SSH settings, Env vars..etc



#### Q: How to change ownership of the project?

**A**: Only admins can change the ownership of the project either through UI or through APIv2. To change ownership through the UI (Only applicable for Public Cloud), access Project Settings → General → Project Owner (dropdown). Once you've updated the owner, click the "Update Project" button.

<img width="1001" alt="Screenshot 2023-08-21 at 5 21 41 PM" src="https://github.com/cloudera/cmlutils/assets/15104580/cfa45abb-0567-4bf6-9591-0410d705cd91">

To modify ownership through APIv2, 

* Via Script : Please refer the example [script](https://github.com/cloudera/cmlutils/blob/main/examples/transfer_project_ownership.py).
* Via Swagger UI : Navigate to User Settings → API Keys → Swagger UI. Generate an API Key on the same page as well.

  > <img width="1443" alt="Screenshot 2023-08-21 at 5 49 40 PM" src="https://github.com/cloudera/cmlutils/assets/15104580/fc4e46ba-8934-4c0c-9c0f-064adffbbaa7">

  > In the Swagger UI, begin by clicking the "Authorize" button and input the bearer API key in the format `Bearer API-key`.
  > Retrieve the project ID using the API `GET - /api/v2/projects`.
  > Employ the PATCH API `/api/v2/projects/{project.id}` to update the project owner.

  > <img width="1508" alt="Screenshot 2023-08-21 at 6 13 45 PM" src="https://github.com/cloudera/cmlutils/assets/15104580/cd6a640c-8d3f-45e8-976e-49fadae5a6f9">

#### Q: How to add collaborators to the project?

**A**: You can add project collaborators to the target workspace either through UI or APIv2.
To add collaborators through the UI, access the collaborators tab within a specific project. You can search for the user by their username or email, assign the appropriate permissions, and then click the "Add" button.

<img width="1019" alt="Screenshot 2023-08-22 at 3 21 27 PM" src="https://github.com/cloudera/cmlutils/assets/15104580/f700c71b-5d3d-43a4-ac4c-88304dbc0bbc">

You can also use the PUT API `/api​/v2​/projects​/{project_id}​/collaborators​/{username}` to add collaborators to the project.

#### Q: After the import, Why do I not see any environment variables in model deployment in the destination cluster?

##### Source

<img width="676" height="343" alt="image" src="https://github.com/user-attachments/assets/b638739a-84eb-4a56-b1e7-f8e8a1f60ac6" />

##### Destination

<img width="670" height="368" alt="image" src="https://github.com/user-attachments/assets/ce763985-fd55-4e3f-b9c7-287e36a155f2" />

**A**: This is expected. After the import, the models will be available in the destination, but it won't be in a started state. The users must click 'Deploy New Build' button and manually configure environment variables while deploying the model.

#### Q: How to Upgrade from older versions of CDSW to CDSW-1.10.2 (Applicable if Source is CDSW)?

**A**: Cloudera Data Science Workbench only supports upgrades to version n from the previous two versions (n-1 and n-2). If you are using a lower version, you must first upgrade to version n-2, or n-1 and then upgrade to version n. Hence, identify the shortest path to upgrade to CDSW 1.10.2. Refer [this](https://docs.cloudera.com/cdsw/1.10.2/upgrade/topics/cdsw-upgrade-parcel.html)

If you are on older version than 1.10.2 and need to know the supported upgrade paths, please reach out to <peter.ableda@cloudera.com> and <chrisv@cloudera.com>





