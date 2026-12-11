Voici la version anglaise sans les anciens numéros. Seule la numérotation chapitre.item reste.

# Z-Anatomy (Unity app): roadmap and feedback

Source: Gauthier's notes (04/17/26 to 07/13/26). Every item has a unique ID (chapter.item), e.g. **3.4**.

## 1. Interface and ergonomics

**Lexicon and definition panels**
- 1.1 Keep the Lexicon and Definition panels always visible. Remove the D and L shortcuts. Let the user resize them vertically by dragging their divider. In the extreme position, the smaller panel stays identifiable through a colored or high-contrast element.
- 1.2 Keep the main collections and their sliders visible in the lexicon. Expand only one collection at a time, within the remaining space. Highlight the button that collapses the lexicon, and use a clear expand/collapse icon (color, shape, size).
- 1.3 Open branches on simple hover and automatically close the other branches, because lexicon navigation is too laborious.
- 1.4 Greatly increase the contrast of the lexicon pre-selection, as in Blender. Do the same for text selection in definitions.
- 1.5 Display the selected structure's name much larger, for example as the definition title.
- 1.6 Speed up definition scrolling with the mouse wheel, which is far too slow.
- 1.7 Activating a structure in the lexicon (LMB on the eye, arrow keys + Enter, etc.) shows all its descendants.
- 1.8 Restore the Lexicon and Definition panels after opening Settings, then Help, and closing it. Alternatively, merge Settings and Help.

**Making interactive elements discoverable**
- 1.9 Give reactive interface elements a vivid color (orange?) so users know in advance what they can click.
- 1.10 Style sliders with an orange handle and/or a rounded frame on a much lighter background. Do the same for the section (clipping) sliders.
- 1.11 Highlight the "eye" icons to prompt the action.
- 1.12 Display options prominently by default whenever something is selected, as in Biosphera. The toolbox was meant to do this, but it is too discreet and gets ignored.
- 1.13 Make the search bar stand out more visually.
- 1.14 Highlight the toggle, the axis and "invert" in the section window, which is ignored even when open.
- 1.15 Show keyboard shortcuts when hovering over a function.
- 1.16 Offer few or no selection modes other than a single click, supported by a tutorial and a more obvious button.
- 1.17 Close the Help and Settings windows automatically after more than 5 seconds of inactivity. Make them look different from the normal interface to show they are special.

**Settings, Help and welcome screen**
- 1.18 Reduce Settings to the license link, the app download link on the website, and possibly the LinkedIn page. Remove the "Developers" and "3D Modeling and Anatomy" sections. Make the full license clearly visible and easy to reach.
- 1.19 Remove "Zoom speed", "Rotation speed" and the two anti-aliasing options.
- 1.20 Remove the forum paragraph, button and link. Replace "Open the forum" with "Download the app", translated into all languages. It links to the local app build hosted on z-anatomy.com.
- 1.21 Merge "Interface", "Tutorial" and "Forum" (the forum can be dropped).
- 1.22 Replace the "User interface" image with the new one. Make it temporary, for example shown only while LMB is held. Make the "Close" button reachable (the image is currently cropped at the bottom) and far more visible.
- 1.23 Show the multi-panel tutorial, large enough, on first launch.
- 1.24 Show the tutorial full screen, with an "X" button to exit before the end.
- 1.25 Improve the design of the welcome window (species and language choice), or remove it.

## 2. Navigation and camera

- 2.1 Add Blender's navigation shortcuts (Numpad). Rotations use 15° increments. The reference is the Z-Anatomy Blender tutorial video.
- 2.2 With the 3D view active, arrow keys rotate by 15° and Shift + arrow switches to orthogonal views. When the cursor hovers the lexicon, arrow keys navigate the lexicon.
- 2.3 Add keyboard shortcuts for orthogonal views and layers (15°, same as Blender).
- 2.4 Constrain the camera so the model fills as much of the visible field as possible. There is nothing else in the scene, so zooming out is unnecessary. The model can still leave the view to the right and bottom.
- 2.5 Reduce those zoom and translation limits for the human model. The human also appears too high in the default view.
- 2.6 "Center" centers on all visible objects, like a "Reset" that does not change object display. It also zooms out to show the whole model.
- 2.7 Frame the cat at the center of the free 3D area (the space not covered by the side panels). Currently it is framed near the lexicon edge after "Center" or after selecting a structure or group.
- 2.8 Alt+H shows all objects of the "active" collections. Without it, users must reach difficult sliders each time they isolate an object.
- 2.9 Selecting a potential search result selects the structure, displays it and centers the view.

## 3. Local view, labels and hyperlinks

- 3.1 Display labels only in local view (Space bar).
- 3.2 Make the "show main labels only" option contextual to local view with labels visible, and reachable from the 3D view. It shows the labels above, below and beside the active label, and each new selection hides the others. In this mode, "lower" labels depend on the selection of the "upper" label containing them.
- 3.3 Hyperlinks display the objects on both sides.
- 3.4 The selection produced by a hyperlink can be used to run functions.
- 3.5 Term recognition (hyperlinks) always favors the longest recognized term. Gauthier can export a "filtered" lexicon without overly generic matches, but a function that always finds the longest match is preferred.
- 3.6 Showing a label from a definition hyperlink displays its line and centers the view on it. The labeled object goes into local view (centered on the labeled parent) with all labels visible and the linked one selected.
- 3.7 Fix the stuck local view. Pressing Space again after entering local view must always restore the objects that were visible when entering it.
- 3.8 Do not display labels during species conversion, where linked labels appear and are hard to hide.
- 3.9 Show video hyperlinks on titles. They currently fail there and when overlapped by a structure hyperlink (e.g. "Joints", elbow capsule). They could be offered only next to the structure's own title, so definitions are not overloaded.
- 3.10 Check label size in Unity versus Blender/.fbx (see mandible).
- 3.11 Adapt the label structure (children/descendants display).

## 4. Sections, visibility and materials

**Sections (clipping)**
- 4.1 Make sections work with "color code" materials too, as they already do in Blender.
- 4.2 Activating a section centers the view on the whole model, otherwise its presence and effect may go unnoticed.
- 4.3 Keep collection filters when the section direction or axis changes.
- 4.4 The skin needs no filtering because it is always affected. The skeleton is non-transparent by default and hidden only for the skull.
- 4.5 Automatically place a section plane on the origin of the selected object(s).
- 4.6 Reverse the section slider direction when the camera points left, with a model facing Y.
- 4.7 Control sliders with the mouse wheel (lexicon + sections).
- 4.8 Clicking a slider position moves the handle there without expanding the layer/lexicon or showing the whole layer.
- 4.9 Users try to move the sections directly in the 3D view.

**Visibility and functions**
- 4.10 "Show insertions" and "Show muscle" center the view on the objects that appear and hide all other objects in the Muscles, Insertions, Skin and Fascias collections.
- 4.11 Fix: Right-click > Hide on a lexicon object leaves some child objects visible.
- 4.12 Fix: hiding a group through the context menu, then pressing Ctrl+Z, does not bring the group back.
- 4.13 Prevent failed calls when "Peel" is mixed with the Space bar. "Peel" does not seem to work with RMB outside the selected object, and it should.

**Materials and rendering**
- 4.14 Tendon: brighter (more white) with lower specular.
- 4.15 Skin: improve the material. Gauthier will share the Unity Hub project so he can edit it.
- 4.16 Lung: too transparent, with display defects.
- 4.17 Nail: too orange, should be off-white. Gland: too saturated. Skin color-code materials: too pastel/desaturated.
- 4.18 Rendering without Ambient Occlusion is less flat and more interesting, though too dark. The highlight on the pre-selected object is also pleasant. This needs tuning.

## 5. Data model: structures and IDs

**Open questions**
- 5.1 Some structures appear in several collections, each occurrence parented to a different structure (e.g. the pineal gland in splanchnology and neurology). How should this be handled?
- 5.2 Some TA2 structures map to several NAV structures. Their NAVIDs are noted separated by ";" in column D of TA2, and the reverse also happens. Is this manageable, and only through that column?
- 5.3 Can 3D objects be parented to a structure represented by a label?
- 5.4 Can the scripts keep the TA2ID and NAVID as data.object in Unity, and keep the label structure in Unity? What difficulties and tools should be expected? The goal is to keep Blender and Unity organized the same way, and to keep everything working when French or other-language structure names change.

**Related feature**
- 5.5 Link certain structures to a "bonus" collection (e.g. incisors, upper teeth) so they behave like a parent without being part of the linear hierarchy.

## 6. Label architecture (Blender → FBX → Unity)

Context: a discussion between Gauthier and infamedavid, 07/09/26 to 07/13/26. It covers the refactor of the Blender > FBX > Unity metadata pipeline.

**Current conventions in Blender**
- 6.1 Lines and labels use the suffixes `.j`, `.t`, `.s` and `.i` in `object.name` and `object.data.name`.
- 6.2 Blender's automatic label rotation depends on these suffixes, which is why they were added.
- 6.3 `.j` and `.i` mainly make it easy to select all lines. These objects are purely visual, are not in the official hierarchy, and could almost be hidden from the outliner. They also serve the "labels of active object only" function.
- 6.4 In the Unity discussion, "anchor" means the `.j` object. The terms "anchor" and "target" were illustrative example names.

**Priority questions**
- 6.5 **A: Which label organization is best long term?** The new `.j>.t` or the old `.t>.j`? The new one lets labels be parented to each other without inheriting Blender's automatic rotation.
- 6.6 **B: Which reference language, and where should the official structure name be stored?** The new NAVID/TA2ID or the old English/French? The new `data.object` or the old custom property? Importing an .fbx with structures named by code orders sibling structures correctly. Using the code as the "reference language" updates names in the app without re-exporting the model.

**Proposal (infamedavid)**
- 6.7 Use FBX custom properties (user properties) to carry explicit metadata to Unity. This is not a hack, and parent/child relationships and Blender collections stop mattering in Unity.
- 6.8 In Unity, the choice between `.j>.t` and `.t>.j` becomes irrelevant. Each object's role is passed as explicit data: label anchor, label text, line, target, parent label, etc.
- 6.9 Blender keeps its suffix system. The refactor changes only the model export, not the existing Z-Anatomy addon (Z-Label, Z-Translate, Z-mirror, Z-display, Z-export).
- 6.10 Automate converting suffixes and other data into properties, through the export script or a user script. Manual editing stays possible.
- 6.11 Properties can also be filled from CSV files (bone and muscle names, languages, taxonomy, etc.), and the Google Sheet can be read from Blender.
- 6.12 Gauthier asked that a hierarchy between labels be added to the test files.
- 6.13 Proposed first step (07/12/26): build a minimal probe in Unity that reads FBX user properties with `AssetPostprocessor`. It checks whether the technical Blender/Unity path exists. The probe is an abbreviated exporter plus a Unity project independent of Z-Anatomy.

**Priorities and agreements**
- 6.14 The priority is answering questions A and B and resolving any Unity blockers. Improving Unity functions comes next.
- 6.15 Optimizing "Z-Export" into two buttons is proposed: a full diagnostic (Find cuckoos, Find crooks, etc.) and a macro running all export steps at once.
- 6.16 Google Sheets ↔ Blender automation is "good to have". It would save a few minutes per export, and end users would see no difference. Two wishes (not priority):
   - Fill the text datablock `0.Translations` from column A of the "Export" sheet, and possibly build that column from the "NAV" sheet columns.
   - Update columns H and I of the Sheet (definitions and the list of what the .blend represents) from the latest .blend in a given folder. For now this is done by hand with Z-Export > List content and copy-pasting `0.Obj_list` and `0.DefList`.
- 6.17 The Sheet has many CSV-like columns. Originally there was one Export column for Blender (A) and one for Unity (B). Extra columns can be removed if unused, but infamedavid says the script can be selective, so nothing needs deleting. Google Sheets exports to CSV through File > Download.
- 6.18 Gauthier asked Emmanuel Garraud for advice on reorganizing the Unity code and has had no reply. He also proposed asking Lluis Vinent and Morgan Le Chénéchal.
- 6.19 Meeting proposed during French office hours (9–12 / 13–17, +5 h for Vietnam). Two .blend files were shared for tests, one with Z-Translate and one with Z-Export.

## 7. Planned features

- 7.1 Add Italian, Polish and Persian for the human and the cat. The option is currently too hidden. It should be off by default, and its effect should be visible as soon as it is activated, without leaving local view or reselecting.
- 7.2 Add Italian, Polish, Greek, Persian and Simplified Chinese to the human model.
- 7.3 **Annotations**, modeled on Sketchfab (text zones, handwriting):
   - Each note has a viewpoint and is hidden when the user leaves that viewpoint.
   - A mini-menu jumps from note to note.
   - The Note tool exits as soon as creation is done, and a show/hide option is added.
   - Notes have a 3D position and size, and the size adapts to content.
   - The line is visible but very thin.
   - In edit mode, the window is placed directly above the chosen location.
- 7.4 Open the file explorer from a folder inside the app's directory.
- 7.5 Let users associate an image with each dissection, chosen from a folder of provided dissections.
- 7.6 Let users create a thumbnail per dissection (screenshot tool). Show their dissections after a series of proposed thumbnail-dissections per region and system, as in Human Anatomy Atlas.
- 7.7 **Game/Quiz mode:**
   - A game panel replaces the side panels.
   - The user chooses the system and difficulty level.
   - Structures are random, with a timer and sounds.
   - Victory and defeat screens, level unlocking and progress saving.
- 7.8 Export the app for Windows, Mac and Linux.
- 7.9 URL widgets pointing to specific structures (to be verified).
- 7.10 Publish on the Z-Anatomy website.

## 8. Blender modeling tasks (for Gauthier)

- 8.1 Model nerves, arteries and veins.
- 8.2 Improve muscle definitions and add Wikipedia links.
- 8.3 Unwrap muscles, blend materials, add normal maps.
- 8.4 Export the complete fur, segmented by hair and region.
- 8.5 Explosion animations: liver, and human carpus and tarsus.
- 8.6 Handle the transparency of internal faces in sections inside Blender.
- 8.7 Add a geometry-nodes setup that gives the skin a thickness (weight paint) and divides it into regions.
- 8.8 Create a Boolean subtraction system with offset, so two meshes mutually exclude each other.
- 8.9 Match the muscle mesh names to the insertion names, e.g. "longissimus" instead of "longissimus of the loins".
