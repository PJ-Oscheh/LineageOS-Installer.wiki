I decided I would create another page for this, just so I have more room to explain. The source of this application is the development version -- once a change is made, it is committed, or "published," to the source. Because of this, the source may be unstable, and as much as anyone contributing should test to ensure there change at least doesn't break the application, you never know what could happen.

- If you want to edit the source, test to ensure your edit doesn't break the application. If you are working on something, it doesn't need to be completed, but the application should still be usable. If you are adding a new button to replace an old one, for example, keep the old button until you test the new one.

- Anyone can edit the source. No change is too small to count. If you make any sort of edit, you can add yourself to message box that appears after clicking "About" in `Form1.vb` (Or add your name where necessary if you use the `cs` branch.

- You may add anything you would like to make the application better, but if you want to modify the application so much that it is basically a different application, please fork the project.

- Understand the source may not be stable.

To build the source, you need to download Visual Studio. The application uses VS 2017 (RC) Community, but most recent versions should work just fine. You will also need to install git on your desktop.

On your desktop, either go to the folder you wish to put (clone) the source in or create a new folder. Open the folder, hold `Shift` and right click in an unoccupied area of the folder. Choose "Open command window here." Following this, type:

`git clone https://github.com/PJBeans/Lineage-OS-Installer.git`

After this, congratulations! You now have obtained the source. You may need to open the project in Visual Studio before you can edit it, but it may appear automatically.

- The `master` branch is the Visual Basic branch. 
- The `cs` branch is the C# branch.

You can choose which language you are more comfortable with, but be warned these are two different applications. As time goes on, we intend to merge ideas design or features from one branch into another.

We hope you contribute to this project! No contribution is too small to count.