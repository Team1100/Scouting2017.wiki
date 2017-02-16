Each tab on the app represents a different subset of data for a match. The scouter can be expected to switch tabs as the match progresses. Below is a summary of each page and important information for filling out the sheet.

#Match Tab

The match tab represents metadata about the match: the scouter's name, the match number, team number, and FMS-assigned robot position.

This app was designed with the intention that 6 android devices would be used, one for each robot on the field, assigned by FMS position. For that reason, the UUID the Bluetooth protocol targets is based on the user's selection for this field. Be careful! If two tablets are sending the same position, it is likely one of them will not be sending its data to the server. If this happens, restart the app then set the correct position. All submitted data is stored locally, so it will be transmitted once the device successfully connects.

Notice: All fields on this page must be filled out in order for the form to accept the data. If fields are left blank, the app will prompt the user to fill them in when they try to submit.

#Auto and Tele Tabs

These pages display scoring information for the robot's performance. The pages represent the two stages of the game but are basically the same layout. 

One important note is the known bug surrounding the Teleop tab. If the tab is not opened before data is submitted, for whatever reason it is never initialized, causing the data to be unreadable from this tab. For this reason, I currently catch the exception and through an error at the bottom of the screen. I will update this if a fix arises.It really shouldn't be an issue tho, as the teleop tab should always have been opened.

#Info

Some checkboxes to get ideas about what might have happened in a match if upon review of data outliers or dramatic changes seem to occur. These should be easy fill-ins at the end of a match.