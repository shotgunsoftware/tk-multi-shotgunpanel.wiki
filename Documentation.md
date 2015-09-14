The Shotgun Panel is a small and lightweight version of Shotgun which runs directly inside artist applications such as Maya and Nuke. In application where the Toolkit integration supports docking, the Shotgun Panel will appear seamlessly docked inside the UI. On the rest of the Toolkit integrations, it will be displayed as a normal window.

The Shotgun panel implements a subset of the concepts found inside the Shotgun web app, and includes an activity stream, access to notes and publishes and a global search function that let's you quickly navigate around to assets and shots in your project. You can work with notes and launch versions for playback in screening room. An extensive actions framework makes it possible to quickly and easily write code to add actions menu items to various points in the UI.

<center>
<img src='images/maya.png' class='drop-shadow'> 
</center>

The Shotgun panel consists of a couple of main UI elements. On top you'll find a *toolbar* with buttons for navigation and searching. Right below the toolbar you have the *details area* which displays information about the item you are currently viewing. This details area is configurable, so if you want to display custom fields or have data that is extra important in your pipeline, it is easy to make it appear here. Lastly, you find a number of *Content tabs*. These all display listings of Shotgun data and makes it easy to navigate around in the Shotgun Panel to quickly browse things like publishes, review versions or see who is assigned to the tasks for a shot.

<center>
<img src='images/overview.png' class='drop-shadow'>
</center>

Below is a brief overview of the different tabs and features available in the Toolkit Shotgun Panel.

## The Activity Stream

<center>
<img src='images/activity_stream.png' class='drop-shadow'>
</center>

The activity stream works just like the activity stream in Shotgun - it shows you all the 
things happening in and around the object you are looking at. Users creating notes, versions
being submitted for review, publishes being created by the pipeline. You can add new notes directly from the activity stream and also reply to existing notes. Attachments will show up automatically and clicking them will show a large preview. 

## Creating and Replying to notes

<center>
<img src='images/notes.png' class='drop-shadow'>
</center>

Creating or replying to a note is easy with the Shotgun Panel. Simply navigate to an activity stream or note details page and click either *create note* or *reply to note*. A dialog will appear where you can type in the note text. You can use `@name` notation if you want to send the note to a specific person - this will add that person to the TO field of the note automatically.

## Notes, Versions, Publishes and Tasks

<center>
<img src='images/tasks_and_versions.png' class='drop-shadow'>
</center>

The notes, versions, publishes and tasks tabs all work the same way - 
by displaying data associated with the current item you are seeing. You can double click an item to focus in on that item. Once you have navigated to a *Publish*, you can view the dependencies for that publish. This is useful if you pipeline is tracking dependency information and gives you instant access to how your assets are interconnected.


## The Info Tab

<center>
<img src='images/info.png' class='drop-shadow'>
</center>

If you cannot find what you are looking for in the other tabs, try navigating to the info tab. 
This holds most of the shotgun fields for your selected entity and you can click on the blue
hyperlinks in order to navigate round to other Shotgun locations.


## Searching

<center>
<img src='images/search.png' class='drop-shadow'>
</center>

If you want to quickly navigate to another location or object in Shotgun, you can use the built-in search function. This is similar to the global search in the main Shotgun web application. Just start typing in the name or description of what you are looking for, and results will start being displayed once you have typed in three characters.


## The Current Work Area and the Home Area

<center>
<img src='images/work_home.png' class='drop-shadow'>
</center>

The icon on the top left navigates you to your current work area. This is typically the task that you are currently working on and is a quick way to get access to notes, review versions and other information relevant to what you are currently working on. This is also the location that the Shotgun Panel always starts up with.

On the top right you find the Home Button. This will take you to a page which displays information
associated with the current user. This includes all the publishes you have submitted, versions you have sent to review, tasks that are assigned to you and all note conversations where you are either participating or stuff that is relevant to you - e.g. notes that are associated with tasks that you are assigned to.



