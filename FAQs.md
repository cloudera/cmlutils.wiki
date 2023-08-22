**Q**: I do not want to migrate all project data into new CML workspaces. How do I ignore/skip certain files and directories?

**A**: The CLI tool recognises a file named `.exportignore` in which you can specify the files/directories either in full or through patterns. You would have to create this file at the root of the CDSW/CML project (i.e., /home/cdsw) before running the export sub-command. The `.exportignore` file follows the same semantics as that of [.gitgnore](https://git-scm.com/docs/gitignore).


**Q**: How to fix the error "REMOTE HOST IDENTIFICATION HAS CHANGED!" or "HOST KEY VERIFICATION FAILED"?

**A**: Remove the host key entry from the file `.ssh/known_hosts` using command `ssh-keygen -R server-hostname-or-IP`. For ex: `ssh-keygen -R '[localhost]:5104'`


**Q**: How to fix the error "SSL: CERTIFICATE_VERIFY_FAILED"?

**A**: To resolve this error, you need to create a bundle of all root or intermediate Certification Authorities (CAs) in .pem format. Save this bundle file and provide its path (ca_path)  inside the `export/import-config.ini` file. This will ensure that Python can locate the trusted certificate and prevent the error from occurring.


**Q**: How to fix the error “configparser.NoSectionError: No section: ‘sample_project’” ?

**A**: It means the utility cannot find a section for the “sample_project” inside `export-config.ini` or `import-config.ini` file. Add the section in the above files, section name is same as project name.