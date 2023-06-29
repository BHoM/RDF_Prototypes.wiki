This toolkit is still experimental. As such, it cannot be included in the BHoM Installer. However, there is demand from users that do not have the possibility to compile a visual studio solution.

Therefore, we made a Release process and a related installer script to allow users to use the toolkit without much trouble. Users can read how to install and update the toolkit in the [dedicated wiki page](https://github.com/BHoM/RDF_Prototypes/wiki/Installation-and-update-instructions). 

This page summarises the Release workflow **for developers**.

### Release process

Since [#113](https://github.com/BHoM/RDF_Prototypes/pull/113), the process is as follows:

1. Each project in the solution has build events that copy the assemblies (DLLs) in two locations:
    A) The BHoM installation folder. 
    B) A central location in the repository: a folder called [InstallerDLLs](https://github.com/BHoM/RDF_Prototypes/tree/main/InstallerDLLs).
 This installer DLL folder is published online as part of the repository. This means that every time we merge a PR to main, also the DLLs get updated. (This is possible because we changed the `gitignore` file to allow to publish DLL files. While this is not ideal and generally frowned upon, it serves our edge case well).

2. There is an installer script, located in the "Installer folder": [Installer folder](https://github.com/BHoM/RDF_Prototypes/tree/main/Installer). This script downloads every DLL from the `InstallerDLL` folder, one by one, and copies them to the BHoM installation folder.

3. The above points means that anything that gets on `main` will be what gets fetched by the installer script. 

This means that any code change that gets merged to main will be fetched by the installer script **without the need for making a new Release in the [Releases page](https://github.com/BHoM/RDF_Prototypes/releases)**. There is only one exception to this:

> :warning: If a change is ever needed on the installer script, the change must be done to the installer script located in the [Installer folder](https://github.com/BHoM/RDF_Prototypes/tree/main/Installer). A GitHub issue explaining the reason for the changes, a branch and a related PR must be done. When the PR is merged, the updated script must be uploaded as part of a new Release in the [Releases page](https://github.com/BHoM/RDF_Prototypes/releases).

### Typical example of doing code changes and users downloading them
The typical workflow is: we create a branch -> we make code changes -> we compile -> we push to the branch -> because the `gitignore` now allows to commit DLL files, the push to the branch includes not only the code changes, but also the compiled assemblies collected into the [InstallerDLLs folder](https://github.com/BHoM/RDF_Prototypes/tree/main/InstallerDLLs), which get copied there automatically through the Build Events -> when done with the branch, if the changes are approved in the related PR, we merge the branch to main.

Then, when an user wants to install the latest release, they simply download the installer script from the releases page -> the installer scripts fetches the files from the [InstallerDLLs folder](https://github.com/BHoM/RDF_Prototypes/tree/main/InstallerDLLs).

### Edge case: users with no access to GitHub
We previously had cases of users in workshops that could not access GitHub for governmental limitations.

These users will need to ask to another person with GitHub access to download all the files in the [InstallerDLLs folder](https://github.com/BHoM/RDF_Prototypes/tree/main/InstallerDLLs) and give it to them. These users will then need to manually copy paste the DLL files into the BHoM installation folder. 

This is a simple action and should be an understandable requirement from a person with strong restrictions on internet access. 