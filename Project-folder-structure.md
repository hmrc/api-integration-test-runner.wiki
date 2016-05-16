###Project folder structure

| Folder/File                                  | Description  |
| -------------------------------------- | ----------------  |
|../resources/features | This will contains the BDD features fiel written in cucumber|
|../resources/features/Invalid-StatusCode.feature | This contains the -ve test case to test the api .|
|../resources/features/Success-StatusCode.feature | This contains the +ve test case to test the api .|
|../scala/helper | Helper class for connections for creating connection|
| ../scala/models | This folder contains the model classes|
|../scala/stepdefs | This folder contains the step definations related to feature file & follow POM (Page object Model ).|
|../scala/utils.config | This folder contains the all the environment related configurations|
|HmrcBuild.scala | This file contains all the dependancy for the project|
|RunSuite.sh | This will run the entire project with @suite tag|
|RunWip.sh | This will run the specific test case with @wip tag|