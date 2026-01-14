# Setup Eclipse to conform to the Kieker Coding Conventions
The Kieker Coding Conventions are a derivate of the  [Eclipse Coding Conventions (ECC)](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/Coding_Conventions.md), which are by themselves a derivate of the  [Java Coding Conventions (JCC)](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html) for Java.

We define two deviations from the ECC, which are:
1. We allow 165 characters per line instead of only 80 characters. As modern screens are way bigger than those decades ago, the limitation to 80 characters in conjunction with human-readable method names results in ugly line-wrappings. To reduce this problem we double the line length.
2. All parameters of methods are declared final as long they are not modified internally in the method.

To setup these changes in Eclipse, we provide the following tutorial.

## Preliminary Information
This tutorial is for Eclipse Indigo. Therefore, the setup may differ in other versions of Eclipse. As we know, people might have different coding conventions in different projects, this tutorial instructs how to setup the formatter and the editor in a project-specific manner. If you want these coding styles to be present in all projects you have to deviate from the given instructions or reproduce the setup for every project.

Now, start Eclipse. Select a project in the **Package- Explorer**. Right-click on it and select the **Properties** option, which is the last entry in the context menu. It opens the properties dialog for the project.

## Setup the Clean Up
* Unfold the **Java Code Style** option and then **Clean Up**. This will open the clean up form in the dialog.
* Check the **Enable project specific settings**. This enables all the dialog options below.

  <img alt="Cleanup.png" src="https://github.com/user-attachments/assets/dddfa1d9-6f45-4e45-bf82-d4d82085bf64" height="500">

* Now click on the **Import...**-button under **Active - Profile**. This brings up a file dialog.
* Select in the file dialog the kieker-eclipse-cleanup.xml. It can be found on git at [/kieker-eclipse-cleanup.xml](https://github.com/kieker-monitoring/kieker/blob/main/kieker-eclipse-cleanup.xml).
* Ensure that the **Kieker - Profile** is displayed as an active entry in the selector below.
* Finally, click on **Apply** to apply the clean up settings.
* If you are not interested in setting up further settings right now, press the **Ok**-button.

## Setup the Formatter
* Unfold the **Java Code Style** option and then **Formatter**. This will open the formatter form in the dialog.
* Check the **Enable project specific settings**. This enables all the dialog options below.

  <img alt="Formatter.png" src="https://github.com/user-attachments/assets/4e52c3cf-88f4-4e4b-ab13-7ce0b31d3726" height="500">

* Now click on the **Import...**-button under **Active - Profile**. This brings up a file dialog.
* Select in the file dialog the kieker-eclipse-formatter.xml. It can be found on git at [/kieker-eclipse-formatter.xml](https://github.com/kieker-monitoring/kieker/blob/main/kieker-eclipse-formatter.xml).
* Ensure that the **Kieker - Profile** is displayed as an active entry in the selector below.
* Finally, click on **Apply** to apply the formatter settings.
* If you are not interested in setting up further settings right now, press the **Ok**-button.

## Setup the Organize Imports
* Unfold the **Java Code Style** option and then **Organize Imports**. This will open the Organize imports form in the dialog.
* Check the **Enable project-specific settings**. This enables all the dialog options below.

  <img alt="OrganizeImports.png" src="https://github.com/user-attachments/assets/c5e2d1f2-f958-43a6-9b00-7fcb81fd2aa8" height="500">

* Now click on the **Import...**-button. This brings up a file dialog.
* Select in the file dialog the kieker-eclipse.importorder. It can be found on git at [/kieker-eclipse.importorder](https://github.com/kieker-monitoring/kieker/blob/main/kieker-eclipse.importorder).
* Ensure that the import order is as displayed in the picture.
* Finally click on **Apply** to apply the formatter setting.
* If you are not interested in setting up further settings right now, press the **Ok**-button.

## Setup the Save Actions
Save actions are applied to the content while saving the file. the are setup in the project properties dialog. If you previously closed that dialog, reopen it by selecting the project in the **Package Explorer**. Right-click on it and select the **Properties** option, which is the last entry in the context menu. It opens the properties dialog for the project.
* Unfold the **Java Editor** option and select **Save Actions**.
* Check the **Enable project specific settings**. This enables all the dialog options below.

  <img alt="SaveActions.png" src="https://github.com/user-attachments/assets/0c365b9b-5217-4ce7-b283-2d4b86819417" height="500">

* Select the options as displayed in the picture.
* Now click on the **Configure...**-button right of the list of additional actions. This brings up the save action configuration.

  <img alt="SaveActionCodeOrganizing.png" src="https://github.com/user-attachments/assets/901ac983-6877-4abb-bd64-8c219b1d9e09" height="500">

* Select the tab **Code Organizing**.
* Select the options as displayed in the picture.

  <img alt="SaveActionCodeStyle.png" src="https://github.com/user-attachments/assets/1a020732-2d28-4cb4-a8ba-4b2182c25080" height="500">

* Select the tab **Code Style**.
* Select the options as displayed in the picture.

  <img alt="SaveActionMemberAccesss.png" src="https://github.com/user-attachments/assets/f630d953-bf76-4728-8bb4-fa29defce604" height="500">

* Select the tab **Member Accesss**.
* Select the options as displayed in the picture.

  <img alt="SaveActionMissingCode.png" src="https://github.com/user-attachments/assets/79c41846-0a29-4611-bf90-49142cd60db6" height="500">

* Select the tab **Missing Code**.
* Select the options as displayed in the picture.

  <img alt="SaveActionUnnecessaryCode.png" src="https://github.com/user-attachments/assets/1632ac78-0c72-4fd2-82d2-b594f0822b96" height="500">

* Select the tab **Unnecessary Code**.
* Select the options as displayed in the picture.
* Now click on **Ok** to accept the setup.
* In the **Save Actions** tab, press **Apply** to apply these settings.
* If you are not interested in setting up further settings right now, press the **Ok**-button.