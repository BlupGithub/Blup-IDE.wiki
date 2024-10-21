# 1.54
**(21 October 2024)**
 - iOS real devices will now appear in the devices panel.
 - Updated UI for the configuration system dialog for Xcode and CocoaPods.
 - Resolved null check error in code generation.

# 1.53
**(12 October 2024)**
 - The user on the "Mini" project plan cannot build an app.
 - Sometimes users cannot use insert code in the "Mini" project plan.

# 1.52
**(16 September 2024)**
 - Realtime collaboration added, now multiple users can work together on the same project.

# 1.51
**(11 August 2024)**
 - [Fix] Logic panel's refresh fixes.
 - Template panel is not opening
 - Some code gen-related fixes.

# 1.50
**(7 August 2024)**
 - [Fix] Cloud Build is not working for new users.
 - Some app building UI improvements.

# 1.49
**(4 August 2024)**
 - Cloud Build Bug Fixes..

# 1.48
**(26 July 2024)**
 - Cloud Build time improved from 4 mins to 1.6 mins.
 - Cloud Build now runs standalone separate from the desktop app.
 - UI improved for the ongoing code generation process.

# 1.47
**(19 July 2024)**
 - Some null check error fixes.
 - Font Weight related bugs fixes.
 - Undo Redo improvements in Designer.
 - Some internal performance improvements.


# 1.46
**(8 July 2024)**
 - Image Cropper added, now user can directly crop the image and use that image in the rectangle widget.
 - Image Picker UI Fixes.

**Bugs Fixes**
 - Some null check error fixes.
 - Guiding lines fixes.
 - Undo Redo improved in Designer.

# 1.45
**(1 July 2024)**
 - Some Internal Bugs Fixes.
 - Text Font Weight Fix.
 - Drag-Drop Images Not Showing In Blup Fix.

# 1.44
**(25 June 2024)**
 - Internal Bugs Fixes & UI Related Fixes.

# 1.43
**(18 June 2024)**
 - Internal Bugs Fixes & UI Related Fixes.
 - App Hanging Issue Fixes.

# 1.42
**(10 June 2024)**
 - Internal Bugs Fixes.

# 1.41
**(5 June 2024)**

**New Functionalities**
 - **Users can now build projects in the cloud without downloading SDKs locally.**
 - When importing or exporting a project, the backend should also be included.
 - Firebase Logic Nodes:
    - Get Current User: A new node to retrieve the current user information.
    - Sign in using email/phone no and password: Another node for user authentication via email or phone number and password.
    - Sign up using email/phone no and password: A node to handle user registration.
    - Sign out: A node to log out the user.
 - Enhancements to the user interface for the bottom logging section.
 - Added the ability to apply border radius to groups.
 - Figma Import: Users can import properties from Figma.
    - **Color, gradient, image, borders, box shadow, textColor, Inner Shadow, Layer Blur**.
 - Auto Spacing (Space Between): Added automatic spacing between elements.
 - Hug and Fixed Size Properties: These properties have been introduced.


**Bugs Fixes**
 - Duplicate values saving for widgets: This issue prevents saving and loading the same values for widgets.
 - The color dropper tool is malfunctioning on Windows.
 - The gradient color picker is not functioning as expected.
 - The "Alt" key drag behavior needs fixing for both groups and smart layouts.
 - Fix issues with ListView text regarding isTextSelectable and TextAlign: There are problems with text selection and alignment in the ListView component.
 - Smart Layout Alignment Fixes for Column Type: Improvements in alignment for column-type smart layouts.
  - Smart Layout Size Evaluation:
    - Changes in the height, width, or radius of smart layout children should not affect the smart layout itself.
    - When undoing the deletion of a smart layout child, the children should return to their correct positions.
    - The size of the smart layout should be correctly evaluated upon deletion or insertion of a child.




# 1.38
**(8 May 2024)**

**New Functionalities**
 - Blup Dashboard animation direction for the tab changed from horizontal to vertical.
 - Now, user can convert element(s) to listview if it is inside a group
 - In Text, Now height and width always show and are disabled according to Text Wrap Type.

**Bugs Fixes**
 - Blup Dashboard Template fixes for thumbnails of templates.
 - [Windows] Key Press is not working in Code Editor.
 - [Logics] Code Gen of Double Helper function nodes for the run trigger.
 - The user is not able to convert to un-listview using right-click menu fixes.
 - [Windows] APIs not working fixed by adding HTTP overrides
 - Group node code gen not working giving error.
 - Layer Panel Selection inside a group elements fixes.
 - [Windows] Doesn't save the correct Project Path while renaming it.
 - Text inside listview, some properties not changing fixes
   - Letter Spacing
   - Line Height
   - Text Wrap

# 1.37
**(29 April 2024)**
- Some Internal Bug Fixes

# 1.36
**(25 April 2024)**

**New Functionalities**
 - Implemented Deleting Wire functionality: Users can now select wires by clicking or dragging on them, and then delete the selected wire by pressing the delete key or by right-clicking and selecting "remove wire.
 - Added hug and fixed size features for Smart Layout: If set to hug, the layout will adjust its size according to its children. If set to fixed, the user can manually set the height or width of the Smart Layout.
- Redesigned the Update Dialog UI.
- Addressed Dark Mode issues affecting some UI elements in the ListView node and account details popup.

**Bugs Fixes**
- Added Loader for Edit Code and Download Code as with new implementation it takes time to generate internal files.
- Code Generation will not show if SDK Binaries do not exist.
- [Dashboard] Tutorial Coach for Blup Dashboard position fix.
- [Dashboard] Rectified an occasional problem where clicking on "Edit project" in Blup Dashboard wouldn't display anything.
- [Design] Addressed an issue where the Camera Widget Library size was not being saved.
- [Design] Fixed the inability of users to apply inner shadow.
- [Design] Corrected an issue where applying border-radius to a Rectangle inside ListView using the property panel was not functioning.
- [Design] Fixed a problem where changing the border side would remove the gradient.
- [Design] Not able to apply Cap for the dashed border.
- [Design] App Logo not saving from Blup Dashboard.
- [Design] Elements on Pasteboard not showing on Layers Panel.
- [Design] Page Name changes not saving.
- [Design] Added a fix for the Expired token used in importing Figma design.
- [Logics] Error Parser Node to parse errors from HTTP node or Sheets API node.
- [Logics] Resolved an issue with the List Node not saving the run-trigger.
- [Logics] Fixed an issue where the run-trigger on select nodes by dragging had a higher width than intended.
- [Logics] Fixed code generation issues for multi-hooks from a single node point through the node.
- [Sheets] BlupSheets API renamed to Sheets API.
- [Sheets] When Deleting a column, it shows other columns deleted in UI.
- [Editor] Cursor position fixes for the enter key and delete key.
- [Editor] Sometimes, pressing the delete key distorts all text.

# 1.35
**(17 April 2024)**

**Blup Bugs**
 - Debug console copy enabled using key C
 - Template Drop Fix.
 - Copy and Paste the page fix.


# 1.34
**(16 April 2024)**

 - Performance improvements implemented for Font Picker.
 - Added SSL flag for downloading binaries in Windows for improved security.
 - Re-updated SDK Binaries download functionality.
 - Strikethrough now matches the color of the text in the Text Component.
 - Re-updated the App Settings UI.
 - Added Dark mode option in the run app and selection interface.
 - Added Hand Tool feature.

**Blup Bugs**
 - Clicking on the home page in a new project no longer causes everything to disappear.
 - The splash screen is now created only once and reused in subsequent builds.
 - Fixed SHA-1 Key generation by adding a flag for AndroidDebugKey.
 - File name changes are now reflected in the dashboard.
 - Fixed bug preventing the Code Editor from opening.
 - Resolved App Logo generation issue.
 - Fixed issue in New Project selection when choosing the home page in Logics.
 - Ensured the Play icon is enabled after native splash creation.
 - Fixed Logics Panel movement on double-clicking the Debug Button.
 - Fixed save templates functionality for decorations and SVGs not being added.

# 1.33
**(5 April 2024)**
 - Blup Code Editor not opening bug fix.
 - app build-related bug fix.
 - Text & Text-field performance improvements
 - SHA-1 Key Generation Bug Fix


# 1.32
**(4 April 2024)**

 - The download and installation SDK process now features a fresh and updated user interface.
 - Tooltips have been implemented to provide helpful guidance to users.
 - Users can now test Blup with additional functionality through the newly added Blup Mini Plan.
 - A flag has been introduced to improve the quality of imported designs from Figma.
 - A new flag has been added to make app pages scrollable, which is particularly helpful when using text fields.
 - The user interface (UI) of the App Settings dialog has been improved and fixed.
 - The Eye Dropper tool now features a better UI design.
 - [Logics] Local variables can now be accessed and modified using getter and setter nodes.

**Blup Bugs**
 - The string displayed in the "Check for Updates" dialog has been fixed to accurately reflect the current version.
 - When the user selects a color with the Eye Dropper, the cursor will now change to a basic shape.
 - The issue with hot reload or hot restart not working during app building has been addressed.
 - If a Socket exception occurs during app building, an automatic re-build process will be triggered.
 - A bug related to the code editor when opening another project in the same window has been resolved.


# 1.31
**(22 March 2024)**

 - Editing of project files is enabled through Blup Code Editor.
 - Now users,  having basic or pro plans can edit project plans.
 - Blup Export file will also have all project files edited by a user so that they can be imported on any other system or by any other user.
 - Added  🌐Connecting / 🌐Connected ✅ to show whether your system is connected to the internet or not.
 - Now, Blup Top Bar in Middel shows the file name with the .blup extension as well.
 - Settings Dialog added, it can be opened from Blup Menu Button-> Blup->Settings. This dialog Have options
   - App Settings
   - Splash Screen
   - Google Maps
   - Blup Settings
   - Plans

**Blup Bugs**
 - If Project files are used on another system, then it will have a separate project created on that system for that user.
 - Import from Figma fixes for alignment of children of imported frames having a smart layout 
 - Import from Figma fixes for Text having a fixed size, and auto height.
 - Import from Figma frame having only a background then it will be imported as a rectangle.
 - Row and Column Widgets-related bug fixes.



# 1.30
**(11 March 2024)**
 - Loader added when changing page
 - Code Generator widget added at bottom of Blup to show the state of code generation whether done or generating.


**Blup Bugs**
 - When **View All Pages** is Clicked, now approx 6 pages come in 1 line to provide a better view for all pages.
 - When the page is not in UI and some of its widgets are fixed under the scrollable page and the code of these widgets is not correct.
 - Add Assets Widget fixed for SVG images.
 - Dragging in Logics Fixed, previously when dragging in Logics it also selected elements in Design from the background.
 - Code Generation of Insert Widgets fixes for some properties when connected from node point in Logics.



# 1.29
**(26 February 2024)**
 - Copy Properties and Paste Properties feature added. Now users can copy properties from one widget and apply them to any other widget.
 - Select from Assets feature, now user can select images from assets that are already added to the project.


**Blup Bugs**
 - Code gen for Right Side Run Trigger for Map Node in Logics.
 - Guiding Lines fix for Vertical distance, on pressing the alt button and Snapping smoothness.
 - Icons Selector not working when a user searches some icon and selects it.
 - Local filtering, searching, and selecting fixed in Logics Right-click Menu.
 - Scroll positions fixes in Logics Right-click Menu. 
 - Node Map[Loigics] - Add/remove Key Pair fixes.


# 1.28
**(18 Feburary 2024)**
 - Copy Fill and Paste Fill feature added. Now users can copy fill from one widget and apply to any other widget.

**Blup Bugs**
 - Dark mode implemented for some left UI and dialogs.
 - Data Parsing Error for DropDown Properties.
 - App Master Parsing Data Error.
 - On-Page Change, sometimes all widgets in pages get selected.
 - Now, changing a page takes less time, and performance for page change improves.
 - Code Generation for Shared Preferences generates an error.
 - Arrow Left and right movement in the textbox fixed.
 - Code Generation for Go Back until fixed.
 - In the code editor, self-import is added.
 - In the code editor, pops are not clearing while typing.

# 1.27
**(9 Feburary 2024)**
 - Feedback Dialog and Update Dailog Dark Mode Implemented.
 - Text Style parsing error fixed when using a text field.

# 1.26
**(8 Feburary 2024)**
 - In Text Properties, Text More Options added that have properties:
    - Line: LineThrough, Underline, Overline, and normal.
    - Overflow: Clip, fade, ellipse, and normal.
    - Case: Uppercase, lowercase, sentence case, and normal.
 - Multi-platform is enabled on blup. Now, users can build the same app for web and mobile as well,
   Users can add multiple breakpoints for an app. 

**Blup Bugs**
 - Figma Bug Fixes & import-related improvements.
 - Some ListView-related bugs Fixes
   - When the rectangle is inside a listview, some properties are not coming or updating like Shadoe, Layer Blur, etc,
   - When text is inside a listview, some properties are coming or applying like color, size, etc. 
 - Some cursors-related bug fixes like cross, text, etc.
 - Gradient-related bug fixes.
 - Shortcut keys not working properly in a code editor
 - The back button not working properly in the code editor add packages menu
 - The delete button not working properly in QT Ai and prompt-generated code appears at the top of the editor
 - Delete project not working properly in Windows

# 1.25
**(20 January 2024)**
 - Some internal Bug fixes. 


# 1.24
**(16 January 2024)**


**Blup Dashboard**
 - Dark Mode enabled 
   - To enable go to help on the top right and check dark Mode to enable
 - Invoices, available plans, and subscriptions dashboard added in settings.

**Blup Features**
 - Performance Fixes.
 - Layer Blur added for Rectangle.
 - App Build Performance fixes.
 - Lock-in AI for sheets and editor

**Blup Bugs**
 - Right-click menu fix when right-click on the layer panel on the item.
 - Some Null Check Error Fixes.
 - Get Global Variable Node Error Fix not showing variables.
 - Some Performance Fixes.


# 1.23
**(8 January 2024)**

**Blup Features**
 - Dark Mode added for Blup.

**Blup Bugs**
 - Logics Right-click menu fixes for free Plan Users as its not allowing to add Node.
 - Some Null Check Error Fixes.


# 1.22
**(2 January 2024)**

**Blup Features**
 - Now, you can directly pair your Android device on wifi and, install build through wifi. Just go to Select device dialog -> click on wifi icon and start pairing on wifi and, after that wifi paired device will be on the devices list.
 - Now, you can apply transparency to Images. 
 - Sentry added to get all issues in the user app.

**Blup Bugs**
 - [Windows] Fonts having special chars are not able to save font files and build the app.
 - [Import from Figma] Images are not saving if having a large amount of data
 - List View bugs of image transparency not getting a correct value.
 - Blup Lock-In according to prices bug fixes.
 - Import and Export from blupx file bug Fixes.



# 1.18 & 1.19 & 1.20 & 1.21
**(26 December 2023)**
 - Internal Build Bug Fixes.

# 1.17
**(23 December 2023)**

**Blup Features**
 - Add pub get and pub upgrade functionalities added in the Logics Console.
 - Locking Blup Phase - 1 
    - [Design] After 3 Pages in Design you need **Basic** plan.
    - [Logics] Custom code in pages other than Home page you need **Basic** plan.
    - [Logics] Custom coding after 10 Pages you need **Pro** plan.
    - [Logics] For accessing 3rd Party SDK Integration from (Pub.dev) you need **Basic** plan.

**Blup Bug Fixes**
 - Set as Home Page Code Gen Fixed.
 - Enter the Key added in Text Property
 - Font color Fixed for Default-Roboto.
 - Fix BoxShadow not removing.
 - Fix CodeGen for Border.
 - Move Across Canvas Fixed.
 - Property Editor Spacing DropDown Overlays Text Fixed
 - Smart Layout Component Copy Paste Fixed.
 - Save Page Name fixed it is not saving previously, that are not on UI
 - Page Heading Adding Page Settings for internal use right now.
 - On Select Tab in Logics, it will automatically switch to Design and vice-versa. 
 - Web code gen fixed, for large width.
 - Page Property Panel For Grid Fixed.
 - Deleted Pages undo not working properly
 - Deleted Projects are not deleted and can be accessed again by creating a new project with the same name.

**Editor bugs Fixes**
 - Backspace Bug Fix.

**Other**
 - Flutter upgrade to 3.16.5
 - Some internal Upragations.

# 1.16
**(12 December 2023)**

**Blup Features**
 - Blup Design, now only shows only 1 page by default 
 - To Show all pages use View All Pages in Page/Layer Panel.
 - Developer Mode  added in Blup Top Menu
   - Download Code for Blup Pro Added
 - Border Property Added features
   - Now, users can apply Border Inside, Outside, and Center
   - Now, the user can apply Dotted Border with Cap and Dash
   - Now, the user can apply a non-uniform Border.
 
**Blup Bugs Fixes**
 - Text Bug Fixes.
   - Vertical Align Implemented
   - Multiline Fix
   - Defatult Min font size set to 9.
 - Navigation Add UI Fixes.
 - Add Pages to Page List UI Fixes.
 - BS Uploader Node adds filenames as a new node point.
 - Change Font From Property Panel to Says Active 
 - The home page deletes the Button Disabled.
 - Fix Upgrade Plans Dialog should come one-time when clicking to upgrade pro.
 - File Menu Button Fixed
 - Change Font From Property Panel to Says Active
 - The home page deletes the Button Disabled.

**Blup Dashbaord Fixes**
 - A back button was added, to go back to the recently opened project.
 - Update Plans Implemented.
 - New UI Implemented.
 - Project Menu Fixes.

**Editor bugs Fixes**
 - While writing code, suggestions, and errors must be corrected in real time.
 - On hitting enter between brackets, a new line must be added with a proper indent.
 - Auto Import fixes for other variables	 
 - Fixing self-import and import for custom files	 
 - Error line showing on the file explorer, when an error is present in the file.
 - Rename file folder bug
 - File not deleting from original path, when cut
 - Go to pop-up fixed
 - Cut file color fixed
 - Deselecting file enabled
	   


# 1.14
**(23 November 2023)**

- Some Internal Bug Fixes

**Blup Login Bug Fixes**
 - The phone number validation removed as it is not working with some countries.

**Design**
 - All Google Fonts added in font picker using more.
 - Install Command LineTools Dialog Fixed for macOS.

**Backend Bug Fixes**
 - Search functionality in Sheets Fixed
 - Right Click Menu is vanishing in Sheets.
 - Save SQL functionality not working correctly fixed.



# 1.13
**(15 November 2023)**
 - Some Bug Fixes.

# 1.12
**(26 October 2023)**
 - Text Height or width not increasing and decreasing when Auto Width & FixedSize.
 - Toolbar UI fixed with new UI
 - Some Release Bug Fixes
 - Backend - Create New Table Widget Added
 - Blup Top Menu UI fixed.
 - Property Panel Glitch fix.
 - Duplicating using shift key fixed.
 - Fonts Loading Fixed.


# 1.11
**(11 October 2023)**

**Blup Designer & Logics**
 - Fixed NodePoints Code generation for all Widget Library Components.
 - Fixed Property panel UI for all  Widget Library Components.
 - Now, Different Borders can be applied from all sides.
 - Now, the weight, fill, grade, and optical size can be applied in Icon Widget.
 - Font Family, Font Weight, and font Size redesign UI.
 - Borders can be drawn to be inside, outside, and center.

**Backend:**
 - When no table is present, "Add New Table" Widget is added. 
 - AWS Lambda fix for new table creation, when a new user logs in for the first time. Users table automatically created.
 - AWS Lambda fix for creation of new rows in the table(Error fix)
 - Empty state for B not showing when no table is present fix.-

**Blup Dashboard:**
 - The "Open Project" button was added to open a blup file directly from the blup dashboard. 

**Code Editor**
 - Right-click menu added in a code editor  with items below
   - Go to Declaration
   - Go to Usages
   - Copy
   - Paste
   - Cut
   - Find in Files
   - Replace in Files
   - Reformat Code
   - Reformat Code 'dart format'
   - Add Package (Pub.dev)
 - Go to Declaration added through ctrl + click.
 - Go to Usages through ctrl + click for base word.
 - Right-click menu fixes in a File Explorer with items below
 - Add a new File & new dart file separately
 - Add an error for the new file, and the new folder exists
 - Error for copy, paste files
 - Hide Optimize/ Run all test file
 - Show the file path on the hover tab- 
 - Upgrade UI with new Code Editor UI-

# 1.10
(25 September 2023)
 - Date Picker Property Panel Fix
 - Time Picker Property Panel Fix
 - Code Editor with new UI
 - Tutorial Coach added for Blup
 - Hover Description UI re-designed in Editor
 - Mini Map added in Logics
 - Fix UI for Editor & Video Player, now video player opens in a new window.
 - Icon Picker redesigned.

**Bugs**
 - Some Figma Frames not importing in the Blup File
 - Import Figma Help ToolTip Added.
 - Image dop fix in Image picker.
 - Generate APK fix in Windows for the blup project files
 - [Color Picker] opacity percentage not increasing/ decreasing by arrow up/down keys.
 - BL: ListView CodeGen | Not working 
 - Save Template [Logics] not saving
 - Logics Name of a node is not saving if it is in an integer node.
 - Logics - Merge output not working
 - Package Id Related Fixes
 - Logics Node Set & Get global var fixes
 - New Material Icons in Icon Picker
 - DropDownMenu widget options property added. 
 - CupertinoActivityIndicator added in Insert->Componenets 
 - Search implemented in Insert->Componenets

# 1.09
(8 September 2023)
 - Learn UI in Blup Dashboard Added
 - Google Services JSON picker UI red-design
**Bugs**
 - Edit App Icon fix in project details
 - Font Fix in Blup.
 - ListView CodeGen-related bug fixes.
 - BD & BL: Text field not retaining text when filled in another text field.
 - BL: Map without Run trigger not working | Needs to be tested more. | Also, on connection it turn
 - BD: Right-click on an element without first left-clicking on it, doesn't open the correct menu options.
 - BD: linear and other gradients value not changing.
 - BL: Run trigger of "print", "map" etc not working without connecting it with 
 - BL: concat node error in codegen 
 - BD: Add the Page Name to the heading of the page canvas.

# 1.08
(21 August 2023)
 - Smart Layout added for Groups
 - Resize and open/close functionality added for layer/ Pages Panel.
 - Resize and open/close functionality added for Property Panel.

**Bug Fixes**
 - Gradients are not working
 - Run Trigger not connected to the print node is not running under build.
 - On Project Init, Logics Tab not showing the page name.

# 1.07
(07 August 2023)
 - New Shortcuts Added.

   | Functionality | Shortcuts |
   |-----|-----|
   | Open/Close Logics | CMD (in macOS) or Ctrl(in Windows) + 1 |
   | Open/Close Backend | CMD (in macOS) or Ctrl(in Windows) + 2 |
   | Open/Close Pages Panel | CMD (in macOS) or Ctrl(in Windows) + 8 |
   | Open/Close Layers Panel | CMD (in macOS) or Ctrl(in Windows) + 9 |

 - Tutorial Coach added to Dashboard to make the user flow better
 - Logics Performance improvements with large no of nodes in Multiple Pages
 - Performance Improvements in Backend.
 - Help Settings come with the menu.
   - Help Center
   - Submit Feedback
   - Ask the community
   - Youtube videos
   - Keyboard shortcuts
 - Keyboard Shortcuts overlay to learn about all shortcuts in blup.
 - Upgrade plans functionality added under Publish Button.

**Bug Fixes**
 - Auto Update crashes the application.
 - Restore the project not working.
 - when creating new project file not working right.
 - Simple Http node not working (The argument type 'Uri?' can't be assigned to the parameter type 'Uri' because 'Uri?' is nullable and 'Uri' isn't.)


# 1.05
(24 July 2023)

 - Project Dependencies Updated
 - Flutter SDK updated to [3.10.6](https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_3.10.6-stable.zip)
 - Min Window Size Width changed from 500 to 768.
 - On-Page Select from Layers & Pages panel, now page moves to enter
 - Help Tip for rect & text comes with New UI
 - Remove SDK Binaries added in Menu under Blup
 - Project id added in project Settings, now user can see their project id.
 - Locked Release for App underpricing
 - Pricing added

**Dashboard Updates**
 - Add Permanent delete & restore functionality.
 - Change Text in Project Options from Archived project to Delete project.
 - Fix all overflows from images and containers
 - Dropdown to select mobile or mobile+web not working correctly UI-wise in windows
 - Apply ImageFilter properties in the below tag images.
 - Change the Blup Pro card color to a purple gradient as shown in the UI
 - Some fonts are not coming, in price cards, and some alignment issues in inside elements.
 - The photo of mobile and mobile+web, resize it i.e. make it responsive, shrink it down when width decreases.
 - Text align center for all the sliders, ex: monthly and annual sliders, align text in the center.
 - Change the color of the loader in submit button from black to white.
 - Align the bottom images accurately, make them responsive


# 1.04
(10 July 2023)

**Backend SQL Updates**
 - Select Row & column by arrow keys.
 - Edit the field by Enter Key. 
**Code Gen Fixes**
 - SharedPreferrences node code gen fixes.
 - Insert Code node fixed for nullable variables.
 - File picker Node code gen fixes.
**BlupDesigner & BlupLightning Updates**
 - Install Command Line Tools UI Fixed.
**Login Fixes**
 - Dial code Fixes & phone no length fixes.
**Web Release enabled.**

# 1.03
(26 June 2023)

**Backend SQL Updates**
 - Added Right Click Menu to Backend SQL Item
 - Add Right Click menu to Backend Head
 - Fixed UI for SQL Code Editor Right Click Menu
 - Delete dialog UI Fixed.
**Backend Sheets Update**
 - Delete dialog UI Fixed.
 - Some minor bugs related to UI fixed. 
**Null safety Updates**
 - The project is migrated to null safety, now the build generated is built with null safety.
 - b_dep migrated to null safety.
**Version Upgrade**
Flutter version updated to [3.10.5](https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_3.10.5-stable.zip)
**BlupDesigner & BlupLightning Updates**
 - GRPC-related code removed
 - Uninstall Library button is added, and now library can be uninstalled.


# 1.02
(9 June 2023)
**New Design for Sheets:** Experience a fresh and modern design for Backend Sheets.

**About Dialog:** Access essential information about Blup through the new About dialog.

**Check for Updates:** Stay updated with the latest Blup features and improvements with the added Check for Updates functionality.

**General Bug Fixes**
 - Update Dialog per Session: Update dialog will now appear only once every session.
 - Version Number in About Fix: Resolved the problem related to the display of the correct version number in the About section.Wid Lib Widget 
 - When Dragging Fix: Fixed the issue where the Wid Lib widget was not functioning correctly during dragging.
 - Wid Lib Widget Auto Deleting Fix: Corrected the auto-deleting behavior of the Wid Lib widget.
 - Multiplier in BL Change Form: Adjusted the multiplier in the BL change form from 20 to 30.
 - Swapping of BL & BS: Implemented the ability to easily swap between BL and BS.
 - Property Alignment Color Fixes: Fixed color inconsistencies related to property alignment panel.
 - Resize Panels BL Fix: Addressed the issue with resizing panels in BL.

**Dashboard Bug Fixes**
 - Back Button in Select Plane Screen: Added a back button for improved navigation in the Select Plane screen.
 - Dashboard Grey Screen Issue Fix: Resolved the occurrence of a grey screen issue on the dashboard.
 - Log Out Button in Account Settings: Included a log out button in the Account Settings section for added convenience.
 - App Name Coming in 2 Lines: Resolved the issue where the app name appeared in two lines in the "Select path to save" section.
 - Save File If Same File Exists: Implemented a counter mechanism to ensure proper file saving when a file with the same name already exists.


# 1.01
(29 May 2023)
 - New UI for Blupsheets SQL.
 - Notification Box For Analyzer comes with New UI.

**Bug fixes:**
 - Code Editor is not opening sometimes through the blup node.
 - Feedback Form Fix in macOS.
 - BlupSheets API Node Fixes for real-time, now real-time & run trigger separated.
 - Fix for another File Re-opens i.e. previously not loading canvases & nodes.
 - Fix Vidoe Url launch on clicking anywhere in Blup.
 - Fix in Code generation for Logic. Especially for Custom Code Node.

# 1.00
 - New UI for Blup Editor & Logics
