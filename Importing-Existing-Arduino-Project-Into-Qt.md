#Work in Progress (May not be comprehensive yet)

This assumes that you already have both Qt, Python, PLatformIO and the Qt Google Test plugin installed

#Step 1
Clone project from git.

Use Source Tree/Git Kraken

or type **git clone https://github.com/tbhova/YSU-Micromouse-SAC-2017.git**

#Step 2
Import project to Qt

**Ctrl + O** or File -> Open File or Project

Select **YSU-Micromouse-SAC-2017.pro** file

#Step 3
Edit your project configuration

###Enter Project settings
Click the folder icon on the left middle of the screen that says **Projects**

###Correct The Build Directories
Note: Do this twice for For the **Teensy** and **Tests** build configurations both

Correct the first part of the Build Directory

I.E. Change **C:\Users\Tyler\workspace** to C:\Users\***UserName***\workspace (with your actual UserName)

###Make Google Tests display correctly
Switch to run tab (at the top in Projects)

Select the run configuration **micromouse**

Uncheck box **Run in terminal**