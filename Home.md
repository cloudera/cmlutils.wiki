A CML command-line utility to seamlessly migrate projects across different environments, such as from CDSW to CML. The migration includes project files stored on NFS, project settings, models, jobs, and applications.

Below are tested and certified versions of the source and target of the various form factors of CML/CDSW.

Migration Type | Source Type | Source Version | Target Type | Target Version
-- | -- | -- | -- | --
CDSW - CML | CDSW | 1.10.2 & onwards | CML Public Cloud (AWS) | 2.0.40 & onwards
CDSW - CML | CDSW | 1.10.2 & onwards | CML Private Cloud | 1.5.1-CHF1 & onwards
CML - CML | CML Private Cloud | 1.5.0 & onwards | CML Private Cloud | 1.5.1-CHF1 & onwards

For CDSW Upgrade to 1.10.2, please refer [FAQs](https://github.com/cloudera/cmlutils/wiki/FAQs#q-how-to-upgrade-from-older-versions-of-cdsw-to-cdsw-1102)



## Known Issue:



Expected Fix Timeline:

| CDV Applications are failing to be imported to the destination workspace |
| *CML Public Cloud*  | *CML Private Cloud* |
| ------------- | ------------- |
| CML2024.04-1   | PvC 1.5.4   |


| Issue | *CML Public Cloud* | *CML Private Cloud* |
| :---         |     :---:      |          ---: |
| CDV Applications are failing to be imported to the destination workspace   | CML2024.04-1      | PvC 1.5.4    |
| git diff     | git diff       | git diff      |
