>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

Welcome to the com.castsoftware.labs.csv.to.master.files wiki!

# Introduction
In short, this tooling allow **quick initialization of the Master Files.** for custom quality rules for a custom language.       
This is useful in the context of new language with numerous quality rules and also when you want to populate your metric tree with generic quality rules.

This is **not** a plug-and-play SDK extension, it is used as a generator to speed the build of a custom extension.

# CAST AIP compatibility

This sample extension code is compatible with all AIP versions. (the final AdgConfigData.xml set setid/propid is unchanged since AIP 7.0.0).

The tooling (Metric Tree generation) is independent of the AIP version (could work with lower versions too).

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.labs.3rdparty.csv.integration/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.labs.3rdparty.csv.integration/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.labs.3rdparty.csv.integration/blob/master/error.png)    | 

This compatibility is linked to the availability of the SQL procedure defining a custom set, for all file types (inheriting from category **APM Sources**). So the availability to other RDBMS is just a matter of porting this SQL function to PL/SQL or T-SQL.

The tooling, that is the generation of Mater Files, is RDBMS agnostic.

# Installation instructions

The tooling, located in **generators** folder, is designed to run interactively from Eclipse/PyDev.
So this extension is supposed to be copied to your **Eclipse workspace.**
It will be used to build another extension, specific to your needs. Only the resulting extension need to be deployed to %PROGRAMDATA%\CAST\CAST\Extensions

# Configuration instructions

The tooling is responsible to generate part of an extension.
The input file (.csv file) need to be adapted, and likely several other variables in the code. Most have been declared as variable, and initialized at begin of the Python module.        
However, some hard-coded values remain here and there (pointed by TODO:  tags)

# Operation instructions

-**provide a CSV file** : copy it at any location, and reference it with **csv_filename** variable.        
-**make sure the column names** (first line of the CSV file) match the default naming described in below table, or adapt the code for the specific column names.        
-**Run the Python Module** with Run As / Python Run.        
-**Check the log**, especially the **Summary** at end of it.        
-**Inspect the generated files** in **output** folder       


| Column name                          | Mandatory / Optional| Column description                               |
| -------------------------------------|:-------------------:|:-------------------------------------------------|
| MasterFindingName                    | M                   | Rule id (string)                                 |
| Severity                             | O                   | Inverted to get the contribution weight          |
| FindingDescription                   | O                   | Rule description                                 |
| BusinessImpact                       | O                   | Violation impact = Rational                      |
| MasterFindingRemediationInstructions | O                   | Remediation instructions to fix a violation      |



# What results can you expect?

Files generated in **output** folder:
_1. Partial metamodel_
1. Master Files

In addition, logs are provided in Eclipse Console (mix of SDK logging and print), with a terminating **Summary.**

# Limitations & potential evolutions

## Limitations

* generated XML files do not preserve the logical order of attributes. This is a known design issue with Python / lxml. An FR has been raised to overcome this annoyance, see [PEP 468 -- Preserving the order of **kwargs in a function.](http://legacy.python.org/dev/peps/pep-0468/)
_*** all QR have same parent TC : The QR are all contributing to a custom Technical Criteria **"Secure Coding - 3rd party analyzers"**, with fixed ID 2103999, declared in SPECContributors.**_
* all QR are of type scopeID/propID
*** techno filters are generated for all standard techno, as of 8.2. This exclude technos from UA profiles.**
** if added, an additional techno would make the requirement to deploy also the corresponding extension.
* MasterFindingName must have no space. It is used directly to generate the propertyName, as well as Rule title.
* Need you more than 999 rules, additional file_no must be reserved in the metamodel.
* more to be listed...


## Potential evolutions

* **list** the "TODO:" in the Python module **generatesMetamodelAndMasterFilesFromCSV.py**
* **run** Master File compiler automatically after Master Files generation, to produce the AdgConfigData.xml (in case no manual change is needed, to overcome the above limitations)
* **Generate** the ADG .pck file referring the AdgConfigData.xml

