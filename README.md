# Maya-SkinWeights-Tool
Paint Skin Weights Workflow Tool for Autodesk Maya
MayaSkin Test10b - Maya 2026 - Drag & Drop Installer
====================================================

INSTALL
1. Extract the entire ZIP to a folder. Keep ALL .py files together.
2. Open Maya 2026 and drag MayaSkin_Installer.py from Explorer into the Maya viewport.
   Alternatively, Script Editor > Python:

   import runpy
   runpy.run_path(r"C:\path\to\extracted\MayaSkin_Installer.py", run_name="__main__")

3. The installer copies five Python files to:
   cmds.internalVar(userScriptDir=True) / MayaSkinTool
   (usually Documents/maya/2026/scripts/MayaSkinTool).
4. A 'MayaSkin' shelf tab and button are created. Select a skinned mesh
   transform or shape BEFORE clicking the button.
5. If Maya asks to allow/load the Weight Editor or Smooth command plug-in,
   review and accept the normal Maya security prompt.

The Test10b main Python script and three companion modules are included
UNCHANGED. No original tool algorithms or skin weights are modified.
The separate launcher and installer only handle startup and file placement.

IMPORTANT
- MayaSkin main script requires a skinned mesh selected on startup.
- Shelf command is Python and launches the ORIGINAL main script via runpy.
- If the old MayaSkin UI is already running, close it before relaunching.
- Existing files with the same names prompt before overwrite; unrelated
  files in the MayaSkinTool folder are left untouched.
- Existing shelf buttons are preserved except ones installed by this
  installer with the same identifying annotation.
- If the shelf is not persisted after restarting Maya, save shelves in Maya.
- No Maya runtime test was possible here. First test in a disposable scene.

UNINSTALL
Delete the MayaSkin shelf button or shelf tab (if no other buttons),
and remove the MayaSkinTool folder from the Maya user scripts directory
ONLY if you have no other files there you want to keep.
