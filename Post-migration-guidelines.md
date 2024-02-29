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

## Prerequisites

Before proceeding, ensure the following:

1. You have access to the `cmlutil` command-line utility.
2. Python and the necessary dependencies are installed.
3. You have a CSV file containing the names of projects to be validated.

## Steps

Follow these steps to validate projects migration using a CSV file:

1. **Create a CSV File**: Create a CSV file using a text editor or spreadsheet software. Save the file with the extension `.csv`.

2. **Format the CSV File**: In the CSV file, list the names of projects to be validated. Separate multiple project names with commas. Each project name should be in its own row.

   Example CSV file content:

       ``` Project-A,Project-B,Project-C ```

3. **Save the CSV File**: Save the CSV file with the project names.

4. **Run the Validation Command**: Open a terminal or command prompt and run the following command:

```cmlutil project validate-migration --project_csv <absolute_path_of_csv_file>```

or

```cmlutil project validate-migration --pc <absolute_path_of_csv_file>```

Note: Replace <absolute_path_of_csv_file> with the absolute path of the CSV file you created in Step 1.
 
