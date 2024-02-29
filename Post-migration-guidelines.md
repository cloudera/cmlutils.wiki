# Manual Verification
* In the target workspace, validate # of Project Files and File size, Project settings
* In the target workspace, the user's public SSH key (User Settings -> Outbound SSH) will be different from the source. Please remember to update the SSH key in all external locations, such as the github repository.
*## ##  After the migration, the Model API key and endpoint URL will be different from the source. Kindly ensure that you update all applications that utilize these APIs.
* Jobs in Target Workspace will have spark addon enabled by default. Please disable or change the spark version if needed.
* Admins can change the ownership of the project post migration. Check the [FAQs section](https://github.com/cloudera/cmlutils/wiki/FAQs#q-how-to-change-ownership-of-the-project).
* To add collaborators to the project follow the [steps](https://github.com/cloudera/cmlutils/wiki/FAQs#q-how-to-add-collaborators-to-the-project).
* You can export the custom grafana dashboards from CDSW and import them to CML following the steps here [Export and import](https://grafana.com/docs/grafana/latest/dashboards/export-import/).
* Validate workloads running within the project. All the Models/Jobs/applications are created in paused or stopped state in the destination workspace, so all the artifacts should be restarted post migration. Before starting the Models, Jobs or Application in the destination workspace, the corresponding workloads should be stopped in the source workspace to avoid any data corruption if both are accessing the same data. 

# Automated Verification

After the migration, you can execute the command below to validate the successful migration of the projects. The provided command will validate the following:
1. The similarity of project files between the source and local directories.
1. The similarity of project files between the local directory and the destination.
1. The consistency in the count of Jobs, Models, and Applications between the source and destination.
1. The similarity in the metadata of Jobs, Models, and Applications between the source and destination.

```cmlutil project validate-migration --project_csv <absol>```
or

```cmlutil project validate-migration --pc <Project Name>```


 
