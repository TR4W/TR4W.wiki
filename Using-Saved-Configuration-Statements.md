## Using Saved Configuration Statements

When TR4W is first installed, all Configuration Statement values are set to their default values. As the user sets things up for a particular station and a particular contest, they change the default values of various statements. Each change causes a Configuration Statement to be written or re-written in either the `TR4W.INI` file or the `CONTESTNAME.CFG` file.

If you wish to reset everything in the program to the default values, you need only delete both the `TR4W.INI` file and the `CONTESTNAME.CFG` file and you will have returned to the state that existed when you first installed the TR4W program.

If, after setting things up for a particular contest and station, you want to record the settings that you have made and the messages you created, you will need to make a copy of the `TR4W.INI` file and the `CONTESTNAME.CFG` file and then rename the copies.

The ability to start with a "clean page" and "keep a copy of a desired setup" is extremely useful when you plan to operate in more than one contest. You can make copies of a stored `.INI` file and its matching `.CFG` and then rename them for use again in a contest at a later time.

### Steps to Re-Use Saved Configuration Files

To re-use previously created and used Configuration Statement files for another contest, do the following:

1. Take the copy of the `TR4W.INI` file you wish to use and rename it `TR4W.INI`. Open the Settings folder in the TR4W folder and paste the new `TR4W.INI` file into it. Since there is an existing one already there, you will be asked if you wish to overwrite `TR4W.INI` — select **YES**.

2. Start TR4W and when the opening screen appears, select the contest that you plan to operate. Fill in all of the places that have blanks on the right-hand side of the opening screen and then click **OK**. (You will not be able to click **OK** unless you have filled in all of the information needed.)

3. If a Contest folder for that contest with the same year already exists, you will be asked if you wish to overwrite the existing file. Since you want to use a different `.CFG` file, click **OK**. If no folder with that name already exists, the program will take you to step 4.

4. The TR4W Main Window will open. Open the **File** menu of the Main Window and select **Open log directory**. In the window that opens you will see a `.CFG` file and perhaps an `.RST` file and a `.TRW` file. Delete the `.RST` and `.TRW` files. Click on the `.CFG` file to open it. If you are asked what program you wish to use to open the `.CFG` file, select **Notepad**. Notepad is a text editor. When you open the `.CFG` file you will see Configuration Statements with values that correspond to the entries you made when you selected the contest. Type `Ctrl+A` to select all of the lines in the file. Then type `Ctrl+C` to copy all of the lines that were selected.

5. Next, find the `.CFG` file you wish to use and open it with Notepad. Put the cursor on the first line in the file and type `Ctrl+V`. That will paste all of the lines you just copied into the `.CFG` file you want to use. Now look at the first `CONTEST NAME = 'name'` statement in the file. Delete all of the lines following that one up to and including the next `CONTEST NAME = 'name'` statement.

6. Save the modified file in the Contest folder in the TR4W folder. Use the name of the `.CFG` file that is already in the folder. You will be asked if you wish to overwrite the existing file — select **YES**.

7. Close the folders that you opened, which will bring you back to the Main Window of TR4W. If you check the function key messages you will see that the default messages have been changed to the ones you had created when you used TR4W previously. Just to be sure, you should exit from TR4W and then restart it. That will cause all of the operating parameters used by TR4W to be set to the values assigned by the Configuration Statements of the `TR4W.INI` file and `.CFG` file that you imported from the saved versions.
