The project `iobserve-analysis` uses Gradle as build tool. When using Eclipse as an IDE, you have to import the `iobserve-analysis` project as a gradle project and not as an Eclipse project. This document contains a step by step how to for importing the ìobserve-analysis` project.

## Prerequisites

* Java 8
* Eclipse, preferably oxygen or later
* Eclipse Checkstyle and PMD plugins from [our repository](https://github.com/ChristianWulf/qa-eclipse-plugin)
* Palladio, installed (optional, as you can develop without an installed Palladio. However, you cannot view or edit any of the produced output models)

## Preparations 

* Start Eclipse and create a new workspace for iobserve
* Make sure that your workspace follows [our Eclipse setup](Eclipse-Setup-for-iObserve)

<img src="https://github.com/research-iobserve/iobserve-documents/blob/master/eclipse/import-projects/iobserve-analysis/eclipse-after-startup.png" width="100%" alt="Eclipse after startup">

## Import iobserve-analysis

* Click on **File** in the menu bar
* Select **Import...**; this opens an import dialog

<img src="https://github.com/research-iobserve/iobserve-documents/blob/master/eclipse/import-projects/iobserve-analysis/menu-import.png" width="100%" alt="Import">

* Select the option **Open existing Gradle project" under "Gradle"

<img src="https://github.com/research-iobserve/iobserve-documents/blob/master/eclipse/import-projects/iobserve-analysis/select-gradle-import.png" width="100%" alt="Select the Gradle import entry">

* Click the **Next >** button; this brings up the Gradle project welcome screen

<img src="https://github.com/research-iobserve/iobserve-documents/blob/master/eclipse/import-projects/iobserve-analysis/import-gradle-welcome.png" width="100%" alt="Wizard welcome page">

* Click the **Next >** button; this switches the wizard to the project import page

<img src="https://github.com/research-iobserve/iobserve-documents/blob/master/eclipse/import-projects/iobserve-analysis/import-gradle-project.png" width="100%" alt="Wizard project page">

* In the **Project Page** select the browse button in the upper right corner for the **Project root directory**; this opens a directory dialog.

<img src="https://github.com/research-iobserve/iobserve-documents/blob/master/eclipse/import-projects/iobserve-analysis/select-project-folder.png" width="100%" alt="Project root directory dialog">

* Use the facilities of that dialog to find the project directory on your volume.
* Select the project folder ìobserve-analysis`
* Click on **Open**; this closes the file dialog and shows the import wizard dialog with the proper project path

<img src="https://github.com/research-iobserve/iobserve-documents/blob/master/eclipse/import-projects/iobserve-analysis/project-selection.png" width="100%" alt="Wizard project page">

* Click the **Next >** button; this switches the wizard
* Click the **Finish** button; this will close the dialog and start the project import. This may take a while.
* After a successful import, your Eclipse instance looks like follows:

<img src="https://github.com/research-iobserve/iobserve-documents/blob/master/eclipse/import-projects/iobserve-analysis/import-complete.png" width="100%" alt="Eclipse after import">
<img src="" width="100%" alt="Wizard project page">
<img src="" width="100%" alt="Wizard project page">
