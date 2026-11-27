# MayaSkin – Skin Weights Workflow Tool

### An XSI-inspired skinning workflow for Autodesk Maya

**Version:** 1.0 (Test10b)  
**Compatibility:** Autodesk Maya 2026  
**Project status:** Active development

## Overview

MayaSkin is a custom skinning toolkit designed to improve the skin weight painting and editing workflow in Autodesk Maya.

Inspired by the skinning workflow of Softimage XSI, the tool focuses on intuitive weight visualization, efficient influence selection, and practical weight editing.

The goal is to improve the artist's workflow while working with Maya's native skinning system.

## Key Features

- Custom color-coded skin weight visualization
- Automatic viewport color updates
- Toggle between native grayscale and MayaSkin color visualization
- Selected influence coverage visualization
- Viewport-based influence selection
- Synchronized influence selection and visualization
- Integrated Weight Editor
- Component-level weight smoothing
- Native Undo/Redo support
- Drag-and-drop installer

## Video Demonstration

[![MayaSkin Video Demonstration](https://img.youtube.com/vi/Diu9LWRWZtk/0.jpg)](https://youtu.be/Diu9LWRWZtk)

[Watch the demonstration on YouTube](https://youtu.be/Diu9LWRWZtk)

## Download

[Download MayaSkin v1.0 (ZIP)](https://github.com/betonlufi/Maya-SkinWeights-Tool/raw/refs/heads/main/MayaSkin_Test10b_Installer.zip)

[View Releases](https://github.com/betonlufi/Maya-SkinWeights-Tool/releases)

## Compatibility

- Autodesk Maya 2026
- Python 3
- Windows installation workflow

The core tool has been tested in Maya 2026. Compatibility with other Maya versions and operating systems has not yet been verified.

## Installation

1. Download and extract the entire ZIP archive to a folder.
2. Keep all included Python files together.
3. Open Autodesk Maya 2026.
4. Drag `MayaSkin_Installer.py` from Windows Explorer into the Maya viewport.
5. A MayaSkin shelf tab and launcher button will be created.

Alternatively, run the following code in Maya's Python Script Editor:

```python
import runpy

runpy.run_path(
    r"C:\path\to\extracted\MayaSkin_Installer.py",
    run_name="__main__"
)
```

Replace the example path with the actual location of the installer.

The installer copies five Python files into the `MayaSkinTool` folder inside Maya's user scripts directory.

The default location is typically:

```text
Documents/maya/2026/scripts/MayaSkinTool
```

If Maya displays a security prompt when loading the Weight Editor or Smooth command plug-in, review the prompt before allowing it.

## Getting Started

1. Open a scene containing a skinned mesh.
2. Select the skinned mesh transform or shape.
3. Click the MayaSkin shelf button.
4. Use the available visualization and weight editing tools.

For a practical overview of the workflow, see the video demonstration above.

## Technical Notes

- A skinned mesh must be selected before launching MayaSkin.
- The shelf command uses Python and launches the original main script via `runpy`.
- Close any existing MayaSkin UI before relaunching the tool.
- Existing files with matching names require confirmation before being overwritten.
- Unrelated files in the MayaSkinTool folder are preserved.
- Existing shelf buttons are preserved, except for buttons created by this installer with the same identifying annotation.
- If the shelf does not persist after restarting Maya, save the shelves manually.

The Test10b main script and its three companion modules are included unchanged. The separate launcher and installer only handle startup and file placement. They do not modify the original tool algorithms or skin weights.

## Uninstallation

1. Remove the MayaSkin shelf button.
2. Optionally, remove the MayaSkin shelf tab if it contains no other buttons.
3. Remove the `MayaSkinTool` folder from Maya's user scripts directory only if it contains no other files you wish to keep.

## Development Status

MayaSkin is an ongoing personal development project.

Future development focuses on improving the skinning workflow, influence management, weight editing, and artist-friendly automation.

Feedback, suggestions, and bug reports are welcome.

## Important

Although the core tool has been tested in Maya 2026, the packaged installer has not been independently runtime-tested.

Always test the tool in a disposable scene before using it in production.

## Acknowledgements

MayaSkin's smoothing functionality builds upon concepts and techniques explored in earlier skin weight smoothing tools:

- **Tom Ferstl** – tf_smoothSkinWeight
- **Ingo Clemens (Brave Rabbit)** – brSmoothWeights

MayaSkin extends these approaches through:

- Maya Python API 2.0 implementation
- Custom stroke-based Undo/Redo support
- Vertex adjacency and skin weight caching
- Performance optimizations
- Locked influence preservation
- Normalization mode handling
- Integration into a custom skinning workflow

### Original Projects

- [tf_smoothSkinWeight by Tom Ferstl](https://www.highend3d.com/maya/script/tf_smoothskinweight-for-maya)
- [brSmoothWeights by Ingo Clemens](https://github.com/IngoClemens/brSmoothWeights)

Special thanks to both developers for their contributions to the Maya community and for sharing their work.


## Author

**Zoltan Vass**  
Character TD | Technical Artist | Maya Tools Developer

- [GitHub Profile](https://github.com/betonlufi)
- [LinkedIn](https://www.linkedin.com/in/zoli-vass-aaa9913a/)
- [Professional Showreel](https://youtu.be/Hp-Coxo68zo)
