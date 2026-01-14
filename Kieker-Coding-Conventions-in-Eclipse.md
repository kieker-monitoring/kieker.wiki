# Setup Eclipse to conform to the Kieker Coding Conventions
The Kieker Coding Conventions are a derivate of the  [Eclipse Coding Conventions (ECC)](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/Coding_Conventions.md), which are by themselves a derivate of the  [Java Coding Conventions (JCC)](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html) for Java.

We define two deviations from the ECC, which are:
1. We allow 165 characters per line instead of only 80 characters. As modern screens are way bigger than those decades ago, the limitation to 80 characters in conjunction with human-readable method names results in ugly line-wrappings. To reduce this problem we double the line length.
2. All parameters of methods are declared final as long they are not modified internally in the method.

To setup these changes in Eclipse, we provide the following tutorial.

## Preliminary Information
This tutorial is made with Eclipse 2025-12. As we know, people might have different coding conventions in different projects, this tutorial instructs how to setup the formatter and the editor in a project-specific manner. If you want these coding styles to be present in all projects you have to deviate from the given instructions or reproduce the setup for every project.

Now, start Eclipse. Select a project in the **Package Explorer**. Right-click on it and select the **Properties** option, which is the last entry in the context menu. It opens the properties dialog for the project.

## Setup the Clean Up
* Unfold the **Java Code Style** option and then **Clean Up**. This will open the clean up form in the dialog.
* Check the **Enable project specific settings**. This enables all the dialog options below.

  <img alt="Cleanup.png" src="https://github.com/user-attachments/assets/43adda0b-5b48-4369-bf62-4a6eb00f69a0" />
 
* Now click on the **Import...**-button under **Active profile**. This brings up a file dialog.
* Select in the file dialog the kieker-eclipse-cleanup.xml. It can be found on git at [/kieker-eclipse-cleanup.xml](https://github.com/kieker-monitoring/kieker/blob/main/kieker-eclipse-cleanup.xml).
* Ensure that the **Kieker - Clean Up** is displayed as an active entry in the selector below.
* Finally, click on **Apply** to apply the clean up settings.
* If you are not interested in setting up further settings right now, press the **Apply and Close** button.

## Setup the Formatter
* Unfold the **Java Code Style** option and then **Formatter**. This will open the formatter form in the dialog.
* Check the **Enable project specific settings**. This enables all the dialog options below.

  <img alt="Formatter.png" src="https://github.com/user-attachments/assets/8540898c-7397-43f6-9bc2-1582866d0c5e" />

* Now click on the **Import...**-button under **Active profile**. This brings up a file dialog.
* Select in the file dialog the kieker-eclipse-formatter.xml. It can be found on git at [/kieker-eclipse-formatter.xml](https://github.com/kieker-monitoring/kieker/blob/main/kieker-eclipse-formatter.xml).
* Ensure that the **Kieker - Profile** is displayed as an active entry in the selector below.
* Finally, click on **Apply** to apply the formatter settings.
* If you are not interested in setting up further settings right now, press the **Apply and Close** button.

## Setup the Organize Imports
* Unfold the **Java Code Style** option and then **Organize Imports**. This will open the Organize imports form in the dialog.
* Check the **Enable project specific settings**. This enables all the dialog options below.

  <img alt="OrganizeImports.png" src="https://github.com/user-attachments/assets/9c29e362-d57a-4cb4-9e5a-588059aabd8a" />

* Now click on the **Import...**-button. This brings up a file dialog.
* Select in the file dialog the kieker-eclipse.importorder. It can be found on git at [/kieker-eclipse.importorder](https://github.com/kieker-monitoring/kieker/blob/main/kieker-eclipse.importorder).
* Ensure that the import order is as displayed in the picture.
* Finally click on **Apply** to apply the formatter setting.
* If you are not interested in setting up further settings right now, press the **Apply and Close** button.

## Setup the Save Actions
Save actions are applied to the content while saving the file. the are setup in the project properties dialog. If you previously closed that dialog, reopen it by selecting the project in the **Package Explorer**. Right-click on it and select the **Properties** option, which is the last entry in the context menu. It opens the properties dialog for the project.
* Unfold the **Java Editor** option and select **Save Actions**.
* Check the **Enable project specific settings**. This enables all the dialog options below.

  <img alt="SaveActions.png" src="https://github.com/user-attachments/assets/7bb0a5f1-f7fa-44ed-98d7-8ca085cabb08" />

* Select the options as displayed in the picture.
* Now click on the **Configure...**-button right of the list of additional actions. This brings up the save action configuration.

  <img alt="SaveActionCodeOrganizing.png" src="https://github.com/user-attachments/assets/e16cd5e1-eab4-4776-9a52-b9a8c904936e" />

* Select the tab **Code Organizing**.
* Select the options as displayed in the picture.

  <img alt="SaveActionCodeStyle.png" src="https://github.com/user-attachments/assets/e7899eed-598a-4c5e-a6b6-33b28956a996" />


* Select the tab **Code Style**.
* Select the options as displayed in the picture.

  <img alt="SaveActionMemberAccesss.png" src="https://github.com/user-attachments/assets/07f415ca-53a7-4069-b3cf-dbc4a7a66b79" />

* Select the tab **Member Accesss**.
* Select the options as displayed in the picture.

  <img alt="SaveActionMissingCode.png" src="https://github.com/user-attachments/assets/5391f748-e6b0-4cfb-ae6b-30b20cdd3730" />

* Select the tab **Missing Code**.
* Select the options as displayed in the picture.

<img alt="SaveActionUnnecessaryCode" src="https://github.com/user-attachments/assets/eab79649-4a8d-4296-865a-7620f3a36e72" />

* Select the tab **Unnecessary Code**.
* Select the options as displayed in the picture.
* Now click on **Ok** to accept the setup.
* In the **Save Actions** tab, press **Apply** to apply these settings.
* If you are not interested in setting up further settings right now, press the **Apply and Close** button.