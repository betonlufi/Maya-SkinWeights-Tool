# MayaSkin – Skin Weights Workflow Tool

### An XSI-inspired skinning workflow for Autodesk Maya

**Version:** 1.1 (Test09)  
**Compatibility:** Autodesk Maya 2026  
**Project status:** Active development

## Overview

MayaSkin is a custom skinning toolkit designed to improve the skin weight painting and editing workflow in Autodesk Maya.

Inspired by the skinning workflow of Softimage XSI, the tool focuses on intuitive weight visualization, efficient influence selection, and practical weight editing.

The goal is to improve the artist's workflow while working with Maya's native skinning system.

## What's New in v1.1

### Weight Editor Improvements

- Automatic column sizing based on influence names.
- Color-coded influence headers matching MayaSkin's influence colors.
- Live synchronization of custom influence colors.
- Hide Zero Weights option for a cleaner and more focused editing workflow.
- Improved readability when working with complex character rigs.

The Hide Zero Weights option hides influences that have no weight contribution across the selected vertices. It is a display-only filter and does not modify skin weights or remove influences from the skinCluster.

### Bug Fixes

- Fixed influence selection from the MayaSkin influence tree while using Maya's Paint Skin Weights tool.
- Improved synchronization with Maya's native painting system.

### Installer Improvements

- Improved shelf creation and launcher integration.
- Support for fresh installations and upgrades.
- Prevention of duplicate MayaSkin shelf buttons.
- Preservation of existing user settings and presets.

## Key Features

- Custom color-coded skin weight visualization
- Automatic viewport color updates
- Toggle between native grayscale and MayaSkin color visualization
- Selected influence coverage visualization
- Viewport-based and influence tree-based selection
- Synchronized influence selection and visualization
- Integrated Weight Editor
- Automatic Weight Editor column sizing
- Color-coded influence headers
- Hide Zero Weights option
- Component-level weight smoothing
- Native Undo/Redo support
- Drag-and-drop installer

## Video Demonstration

[![MayaSkin Video Demonstration](https://img.youtube.com/vi/Diu9LWRWZtk/0.jpg)](https://youtu.be/Diu9LWRWZtk)

[Watch the demonstration on YouTube](https://youtu.be/Diu9LWRWZtk)

Note: The video demonstrates an earlier version of MayaSkin. Version 1.1 includes additional features and improvements.

## Download

**[Download MayaSkin v1.1 (ZIP)](https://github.com/betonlufi/Maya-SkinWeights-Tool/raw/refs/heads/main/MayaSkin_v1.1.zip)**

[View Releases](https://github.com/betonlufi/Maya-SkinWeights-Tool/releases)

[Download previous version – v1.0](https://github.com/betonlufi/Maya-SkinWeights-Tool/raw/refs/heads/main/MayaSkin_Test10b_Installer.zip)

## Compatibility

- Autodesk Maya 2026
- Python 3
- Windows installation workflow

The tool and the v1.1 installation workflow have been tested in Maya 2026. Compatibility with other Maya versions and operating systems has not yet been verified.

## Installation

1. Download and extract the entire ZIP archive to a folder.
2. Keep all included Python files together.
3. Open Autodesk Maya 2026.
4. Close any existing MayaSkin windows.
5. Drag `MayaSkin_Installer.py` from Windows Explorer into the Maya viewport.
6. A MayaSkin shelf tab and launcher button will be created.

Alternatively, run the following code in Maya's Python Script Editor:

```python
import runpy

runpy.run_path(
    r"C:\path\to\extracted\MayaSkin_Installer.py",
    run_name="__main__"
)
```

Replace the example path with the actual location of the installer.

The installer copies the required Python files into the `MayaSkinTool` folder inside Maya's user scripts directory.

The default location is typically:

```text
Documents/maya/2026/scripts/MayaSkinTool
```

If Maya displays a security prompt when loading the Weight Editor or Smooth command plug-in, review the prompt before allowing it.

## Upgrading from a Previous Version

1. Close all existing MayaSkin windows.
2. Download and extract the latest installation package.
3. Run the new installer using the installation steps above.
4. Use the updated MayaSkin shelf button to launch the tool.

The installer is designed to preserve existing user settings, saved influence colors, presets, and unrelated files.

## Getting Started

1. Open a scene containing a skinned mesh.
2. Select the skinned mesh transform or shape.
3. Click the MayaSkin shelf button.
4. Use the available visualization and weight editing tools.
5. Click Open Weight Editor to access component-level weight editing.

For a practical overview of the workflow, see the video demonstration above.

## Technical Notes

- A skinned mesh must be selected before launching MayaSkin.
- The shelf command uses Python to launch the tool.
- Close any existing MayaSkin UI before relaunching the tool.
- Unrelated files in the MayaSkinTool folder are preserved.
- The installer is designed to prevent duplicate MayaSkin shelf buttons.
- Hide Zero Weights is a display-only filter and does not modify actual skin weights.
- Influence selection works with Maya's native Paint Skin Weights tool.
- MayaSkin uses Maya's native skinning system.

The v1.1 release is based on the Test09 development build.

## Uninstallation

1. Remove the MayaSkin shelf button.
2. Optionally, remove the MayaSkin shelf tab if it contains no other buttons.
3. Remove the `MayaSkinTool` folder from Maya's user scripts directory only if it contains no other files or settings you wish to keep.

## Development Status

MayaSkin is an ongoing personal development project.

Future development focuses on improving the skinning workflow, influence management, weight editing, performance, and artist-friendly automation.

Feedback, suggestions, and bug reports are welcome.

## Important

MayaSkin v1.1 and its installer have been tested in a live Autodesk Maya 2026 environment by the developer.

However, different character rigs, scene configurations, and production pipelines may behave differently.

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
