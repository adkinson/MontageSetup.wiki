Welcome to the MontageSetup wiki!

MontageSetup was developed by Joshua Adkinson to streamline the channel labeling and configuration process in the BCM EMU. The software helps:
- Layout the ordering of channels with respect to the way the hardware has been connected to the amplifiers
- Streamline the channel naming process
- Transmit the channels to each Blackrock NSP
- Generate an Excel spreadsheet of the montage

Start an instance of the application by typing ‘MontageSetup’ into the MATLAB command window. You may first need to check whether the repository has been added to the MATLAB paths.

On startup, the application shows a panel on inputs and buttons on the left and a table to the right.

![MontageSetupWindow]()

Generally speaking, the application was designed so that the user starts at the top of the left panel and works their way down.

1. Input the Patient ID Code
2. Click Configure Cabling. This will open a new window called MontageSetup Wizard.
    1. Input number of each device presented into the entries on the left.

![MontageSetupWizard1]()

Once completed, click ‘Generate Layout’ to get a connection diagram.

![MontageSetupWizard2]()

If you are happy with the layout, click ‘Apply’ which will close the window and modify the table on the main application.

The Empty Channel Handling panel allows the user to determine the settings for channels not connected into the system. Unchecking the box will keep any empty channels from being recorded.

>[!TIP]
>For NSP1, the Empty Channel Handling panel can be kept with its default configurations.

4. Use the ‘Add/Edit Array’ Panel to input channel names into the table on the right. Click on Channel Label 1 field to begin. **Do not click on the header, click on the cell/field itself.**
    1. Since most of the channels on the montage are sEEGs, the only things that need to be adjusted are:
        1. Array ID: the name of the electrode - You need to keep the same name as on paper montage, include upper and lower case letters but NO underscores.
        2. Number of Contacts- use the number that is circled to left of column on the paper sheet
        3. T-Bar/Pin ID: this denotes the position of the first contact on the montage. You can adjust it here or, in the table on the right, click the row to start.
    2. When satisfied with the inputs, click ‘Apply’ to populate the table. - Actually click “write array to table”. Do not click this twice. Then click on the next empty field in ChannelLabel that you want to populate with the electrode name. Check that your next label matches the numbers on the sheet.

>[!IMPORTANT]
>Blackrock can only accept label names of a certain character length (15 characters). MontageSetup has been made to warn the user that a name is getting close to being too long and preventing inputs that are too long.
For NSP1, the Empty Channel Handling panel can be kept with its default configurations.

5. Once all labels have been input, select the channel in the table that acts as the reference then click ‘Set as COM’. This will append a ‘C’ to the beginning of that channel.
6. Like the reference, select the channel in the table that acts as the ground then click ‘Set as GND’. This will append a ‘Z’ to the beginning of that channel.

>[!TIP]
>The application only allows one reference and one ground. Selecting a new channel as ref/gnd will remove the ‘C/Z’ prefix from the previously selected ref/gnd.

Once micro-electrode hardware has been setup, the sheet labeled NSP2 can be used for configuring/labeling NSP2. The process is similar to what was done in step 4 above, but the drop down menu option at the top of the ‘Add/Edit Array’ panel allows you to switch to ‘micros’. This will make some automatic adjustments to the configuration.
REMINDER: There are only 8 micros per entry.
REMINDER: Start micros from A1 regardless of the relation to the macros contacts. Go through each bank, including empty ones. For instance, if P1 is not used (using P2, P3 and P4), start from 9 (you start from 1 and leave 1-8 empty for P1). Follow this method incrementally for both hemispheres. Micros are INDEPENDENT from the macros.
- Every time that you troubleshoot and change the electrodes in each physical bank on the headstage, apply the new configuration to central (using the Montage GUI) and save it as the .ccf file (from central), as well as saving it in excel format (using the Montage GUI - see directions below) and replacing the original excel file with the updated one. 

When you are satisfied with the table:

1. The Empty Channel Handling panel allows the user to determine the settings for channels not connected into the system. Unchecking the box will keep any empty channels from being recorded.
2. Click ‘Apply Tables to Central’ to update the channel labels in Central.
3. In Central, save the newly updated hardware configuration. File>Save System Settings>XXX.ccf (XXX is patient ID)
4. In Montage Setup, Select File→Save to Excel. The save dialog should place you in the ‘Electrode Montages’ folder found on the Desktop with an autogenerated name using the Patient ID field (XXX_montage.xlsx). Folder is located on Desktop>Electrode Montages. Don’t change the name.
    1. Create the patient’s Datafile directory on the ECoG server (Z:\ECoG_Data\XXXDatafile) 
    2. On the patient’s ECoG server directory (Z:\ECoG_Data\XXXDatafile\) create other subdirectories for the patient “IMG” “DATA” “BEHAV” “INFO”
    3. Copy the Excel file to the ECoG server (Z:\ECoG_Data\XXXDatafile\INFO\) so the Research Coordinators have access to the montage ASAP.