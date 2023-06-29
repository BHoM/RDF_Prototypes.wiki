### Installation instructions

1. Close every instance of Rhino, Excel, Revit that you have open.
2. Run BHoM Installer, which you can download from https://bhom.xyz. When you download it, if you get any security warning, please ignore it. In your browser, choose "keep anyway". When opening the installer, please select "More info" and then "Install anyway".
3. Download the `OnlineInstaller.zip` from the new release on the [release page](https://github.com/BHoM/RDF_Prototypes/releases).
4. Unzip `OnlineInstaller.zip` anywhere and run the file **`Run_Online_installer.bat`**, which will fetch additional files from GitHub and add them to the BHoM installation folder. A [command window](https://github.com/BHoM/RDF_Prototypes/assets/104036071/a248528b-adb1-4c9b-b130-fb0a876eeeae) should pop up informing you about the progress and success of the installation. 
    > You may get a [windows defender message](https://github.com/BHoM/RDF_Prototypes/assets/104036071/be6b8aa5-c1f4-4b09-a7be-253d3a3fc980) that can be bypassed by [clicking on ](https://github.com/BHoM/RDF_Prototypes/assets/104036071/05e868cf-75bf-40e1-b45a-7ce6bc950dc2)
on `More info` and `Run anyway`.  
5. Install [Github Desktop](https://desktop.github.com/) if you don't have it. Clone the main BHoM repo on your machine by going in: https://github.com/BHoM/BHoM and then click the [green button "Code" -> Open Github Desktop](https://user-images.githubusercontent.com/6352844/175961105-d8e4de3f-ad3f-4610-bfeb-32b8ee51a0cc.png). This will download the main BHoM repo in some folder on your machine. From Github desktop, you can check the folder where the BHoM repo is stored by clicking "Show in explorer" or pressing `CTRL+Shift+F`.

> ### 🤖 Note for Developers
> <details>
> You can replace step 3 and 4 with cloning and compiling the VS solution contained in this repo.
>  
> There's a Post Build Event that copies the needed assemblies into the BHoM installation folder.
</details>

### Optional additional steps
The following steps enable additional functionality that may be useful when creating ontologies with this toolkit.

7. Go in the [Grasshopper examples folder in this repo](https://github.com/BHoM/RDF_Prototypes/tree/main/Grasshopper%20examples) and grab any Grasshopper example file and open it. 
(https://github.com/BHoM/RDF_Prototypes/assets/104036071/015b600d-0236-4bf4-9c72-4181149c8284)

8. The example may give you an error related to "could not find local repository". Please specify the parent directory where the BHoM repository is stored ([one folder up from the folder of step 5](https://user-images.githubusercontent.com/6352844/180073061-6829ed5a-202f-4326-84b8-ed1c0632cb7d.png)) to the input `GitRootPath` of the component called `LocalRepositorySettings`, see [this example](https://user-images.githubusercontent.com/6352844/175962449-8877f7c8-9deb-4db6-9830-3dd062b7156c.png
).
9. At this point, the example file should work with no error. 
    - If you still have the "local repository" issue from the previous step, make sure you are specifying the correct folder in the `LocalRepositorySettings` component. See the previous step instructions. The folder path must be the path of the parent folder of the BHoM folder.
    - If you cannot see BHoM components when you open the example `.gh` file, the installation likely went wrong. Please [Uninstall BHoM from Windows control panel](https://user-images.githubusercontent.com/6352844/175970063-cc689283-52be-4db9-86a2-094a13b63d8e.png) and start from scratch.

# Update instructions

If you have RDF_Prototypes working on your machine but you want to update it to the latest commit, please repeat step 3 and 4.