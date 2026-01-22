> [!IMPORTANT]
> **Outdated information**
> As of 2025, we are no longer using this wiki page to store release notes of the components.
> Instead, we now ship our version with Github releases.
>
> Please go to the [release page](https://github.com/shotgunsoftware/tk-multi-shotgunpanel/releases) of this repository for up-to-date information.
>
> This page is only kept for historical purposes.

---

Welcome to the release notes for this App. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v1.9.2
**2024-Dec-6**

* Adds a filter presets feature. Filter presets pre-defined in the configuration can now be toggled on or off in the UI and allow for more complex server-side filtering.
* Adds the ability to configure which sort fields appear in the Tasks tab sort menu.


# v1.9.1
**2024-Sep-9**

* New build resources yml
* Fix RGB CSS warning
* Fixup blank home icon when FPTR user has no thumbnail defined

# v1.9.0
**2024-Mar-26**

Rebranding component for Flow Production Tracking

# v1.8.10
**2024-Feb-28**

Reverts proposed fix for dialog object container.

# v1.8.9
**2024-Feb-14**

Add refresh button and bug fix for creating the dialog widget.

# v1.8.8
**2023-Dec-04**

Add support for SG entities in the filtering search bar

# v1.8.7
**2023-Oct-27**

Bug fix for Task assign.

# v1.8.6
**2023-Mar-02**

Extend the listing of entities from 50 to 200 items. Display a message regarding the maximum number of items displayed and partial data loaded from ShotGrid. 

# v1.8.5
**2023-Jan-04**

Fix an issue where The `Update task` actions were clickable even if the task action was already done.

# v1.8.4
**2022-Oct-26**

Enhanced Notes actions

# v1.8.3
**2022-Sept-1**

Additional improvements as well as fixed various bugs.

*Details:*

* Replacing call to QtCore.QCoreApplication.processEvent with a call to only repaint the widget to show close message
* The processEvents call was causing the whole DCC application to quit before the SG panel app had fully shut down, as well as any other apps that were not yet shut down would never have properly closed.
* Adds a new Sort and Filter menus to the My Tasks tab, and implement filter menus for Notes, Versions and Publishes tabs.
* Adds tk-framework-qt-widgets v2.10.5 as the required minimum.

# v1.8.2
**2022-Mar-28**

ShotGrid branding updates.

# v1.8.1
**2021-Dec-1**

Replacing shotgunsoftware urls with Autodesk Knowledge Network and ShotGrid Developer Documentation pages.

# v1.8.0
**2021-Jun-02**

Rebranded to ShotGrid

# v1.7.2
**2020-May-27**

Improvements to how the UI is built to allow for more customization, and minor improvement to note thumbnails.

*Details:*

The panel entity tabs are built dynamically at runtime based on tab definitions via a hook. Added new hook `shotgun_filters_hook` that defines the Shotgun filters used to retrieve the data displayed in the panel tabs. Added new hook method that is called on double-clicking an entity.


# v1.7.1
**2020-Mar-16**

Updated Maya hooks to not use PyMEL, for Python 3 compatibility.

# v1.7.0
**2020-Feb-12**

Adds Python 3 support.

# v1.6.4
**2019-Sep-16**

Fixes an issue when copying a path from the action menu to the clipboard in certain versions of PySide2.

# v1.6.3
**2018-Aug-07**

Added Mp4 to Valid Extensions

# v1.6.2
**2018-Jul-31**

We no longer attempt to navigate the panel in no-display mode.

*Details:*

We now verify that the app's engine.has_ui is True before attempting to navigate the panel when changing context. 

# v1.6.1
**2018-May-30**

Fixes a crash bug when script-key auth is used and the no Shotgun user can be determined.

*Details:*

If authenticated using an api script key, if the OS current user doesn't match a user name in Shotgun then we store a None for the context's current user. In that situation, we had both a crash bug on launch, as well as various broken features in the panel. This release fixes the crash bug, and handles all other issues gracefully.

# v1.6.0
**2018-May-18**

Adds support for importing publishes as clips in Hiero and Nuke Studio.

*Details:*

The panel app can now be configured to allow certain types of publishes (images, image sequences, etc) to be imported into Hiero/Nuke Studio as clips. 

# v1.5.4
**2018-Feb-14**

Tweaks and bug fixes to playlist actions.

# v1.5.3
**2018-Feb-12**

Fixes an issue with playlist status not working on modern sites.

# v1.5.2
**2017-Jan-22**

Adds fallback logic for determining Nuke frame ranges.

*Details:*

In the event that a template isn't available, the Nuke import actions will now attempt to parse a frame range from the path of the frame sequence on disk. This behavior mimics that of tk-multi-loader2 and helps ensure that the correct frame range is always set in Nuke Read nodes.

# v1.5.1
**2018-Jan-19**

Minor fix to address an issue in Houdini

# v1.5.0
**2018-Jan-09**

Added support for action groups and an add to playlist action for versions.

# v1.4.9
**2017-Dec-06**

Updated metrics logged

# v1.4.8
**2017-Sep-09**

Play in sg panel now navigates to media player

*Details:*

This changes the behaviour of the sg panel so that if you click the play icon for a version, it will navigate you to the sg media center page rather than screening room which was previously the case. Back when we originally wrote this code, the media center was not yet released and they did not have proper urls that you can navigate to. This change aligns the behaviour in the panel with what you get in other parts of Shotgun.


# v1.4.7
**2017-Aug-17**

Stops app init when there's no GUI. This resolves issues when PySide is not available.

# v1.4.6
**2017-Aug-16**

Minor styling tweaks to address some issues in Houdini 16.

# v1.4.5
**2017-Aug-10**

Styling tweaks for Houdini 16 compatibility.

# v1.4.4
**2017-Jul-26**

Publishes associated with versions are now correctly displayed.

# v1.4.3
**2017-Jun-27**

Removes the browser hierarchy view in favor of the previous search UX.

*Details:*

The UX for searching Shotgun for an entity has been reverted back to what it was prior to the v1.4.0 release.

# v1.4.2
**2017-Jun-12**

Adds panel load actions for 3dsmax 

# v1.4.1
**2017-May-25**

Fixes issue with panel startup display

# v1.4.0
**2017-May-04**

Support for context switching, new actions and polish

*Details:*

- Adds context switching support as a new feature that can be opted into by enabling a setting.
- Retina friendly icons
- Lots of general polish
- Added default houdini actions
- Added image plane support to maya
- Added nuke studio actions
- Improved formatting and hints
- improved tab management
- fixed bug where time stamps were reported incorrectly
- fixed bug where sometimes the ordering of items would be incorrect


# v1.3.3
**2017-Mar-14**

Removes problematic profiles from png files used as icons.

*Details:*

This will silence libpng warnings from Qt when the png files are loaded as pixmaps. This is a second attempt as this profile stripping, and uses ImageMagick's "mogrify" command to achieve the desired result, which maintains color consistency.

# v1.3.1
**2017-Feb-06**

Added missing app class member doc url

# v1.3.0
**2017-Jan-30**

Adds a new menu icon for the Shotgun Panel app.

# v1.2.14
**2017-Jan-16**

Updated to use open sans font.

# v1.2.13
**2016-Dec-05**

Sets the minimum-required version of tk-framework-qtwidgets to v2.5.10.

# v1.2.12
**2016-Nov-21**

Make Shotgun Panel lists items when the user is in site context.

*Details:*

When the user is in site context, the Shotgun Panel now lists all user's items in the Notes, Versions, Publishes and Tasks tabs.

# v1.2.11
**2016-Nov-08**

Clears an internal reference to the current panel when it is closed by Qt.

# v1.2.10
**2016-Nov-04**

Properly handles garbage-collected panel widgets during context change.

# v1.2.9
**2016-Nov-01**

Adds basic support for on-the-fly context changes.

# v1.2.8
**2016-Oct-25**

Tweaks to hyperlink styling. This incorporates styling cues provided by the qtwidgets framework.

# v1.2.7
**2016-Aug-10**

Added startup splash screen

# v1.2.6
**2016-Jul-08**

Adds support for the site context.

# v1.2.5
**2016-Feb-25**

add Tasks tab to layout when working on a Task

*Details:*

This allows you to see who else is working on the same Shot or Asset you are.


# v1.2.4
**2016-Feb-19**

Added user activity metrics for particular actions

# v1.2.3
**2015-Nov-24**

Fixed bug preventing the version history tab from displaying correctly.

# v1.2.2
**2015-Nov-24**

Fixed minor issue with references to refactored overlay system.

# v1.2.1
**2015-Nov-23**

Added API methods for navigation

# v1.2.0
**2015-Nov-23**

Now uses v4.x.x of the shotgunutils framework.

# v1.1.0
**2015-Nov-10**

Migrated reusable components into frameworks. Misc fixes and polish

*Details:*

- Moved several widgets out from the app and into the qtwidgets framework for easier reuse.
- Upgraded to use v3 of the shotgun utils framework. Refactored to use background task manager.
- Fixed an issue in Houdini where action menu items were positioned incorrectly.
- Fixed an issue a task query using the incorrect logic


# v1.0.6
**2015-Nov-09**

Right aligns action menus with action buttons to prevent them from displaying offscreen.

# v1.0.5
**2015-Oct-09**

Added actions hook for Flame.

# v1.0.4
**2015-Sep-15**

Updated hooks and configuration to not include rv launch action.

# v1.0.3
**2015-Sep-14**

First public release of the Shotgun Panel.


























































