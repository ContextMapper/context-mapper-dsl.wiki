## Eclipse
Since this is an Xtext project you need an Eclipse IDE to work on it. Download the **Eclipse IDE for Java and DSL Developers** from [here](https://www.eclipse.org/downloads/packages/). The latest version of eclipse we worked with is [2019-12](https://www.eclipse.org/downloads/packages/release/2019-12/r/eclipse-ide-java-and-dsl-developers).

## Additional requirements
Before you can import the project, you have to install the **Tycho Configurator** m2e connector:

1. Start your Eclipse
2. Open the maven preferences page: _Window -> Preferences -> Maven_
3. Under _Discovery_ press the button _Open Catalog_ and search for _Tycho_. You should find the _Tycho Configurator_:

<img src="./images/tycho-configurator_installation.png" width="500px">

4. Select the Configurator and press _Finish_.
5. An eclipse installation wizard will appear. Go through the wizard to finish the installation and restart eclipse.


## Importing the project
After having installed the Tycho Configurator you can import the project with as an existing maven project:

<img src="./images/maven_import_existing_projects.png" width="500px">

Choose the directory in which you cloned the project as root directory and select all projects:

<img src="./images/import_context_mapper_project.png" width="500px">

## Build in Eclipse
The imported project will have a lot of build errors. This is because some Xtext sources have to be generated first. An Eclipse launch configuration called 'GenerateContextMappingDSLInfrastructure' is delivered with the project:

<img src="./images/GenerateContextMappingDSLInfrastructure_Launcher.png" width="500px">

Run this launch configuration (yes, even if there are build errors). As soon this has completed, please execute a clean build with _Project -> Clean... -> Clean all projects_. 

That's it. You should have a clean workspace without build errors now.
