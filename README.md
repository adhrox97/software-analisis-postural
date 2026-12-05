# Computer Vision–Based Postural Analysis System

Research software developed for the electronic engineering thesis **“Desarrollo de un sistema para el análisis postural en centros de acondicionamiento físico utilizando visión por computador”** (Development of a computer vision-based postural analysis system for fitness centers).

The project explores the use of Kinect depth and RGB data, image processing, geometric measurements and 3D visualization to support the study of body posture. It combines data acquisition, measurement, visualization and historical records in a desktop application.

## Features

- RGB and depth-frame acquisition through the legacy Kinect Python interface.
- Color-marker detection using HSV image processing with OpenCV.
- Geometric distance and angle measurements from detected points.
- Depth-derived profiles, 3D mesh generation and visualization.
- Local record management and measurement history using SQLite.
- Embedded graphs for recent measurements, comparison of three depth profiles, and angle comparison across up to ten measurement dates.
- Qt-based interface with account and record-management workflows.

## Technical stack

| Area | Technology |
| --- | --- |
| Runtime | Python 2.7 (original research environment) |
| User interface | PyQt5 / Qt Designer, Qt SQL |
| Acquisition | PyKinect, Kinect sensor, Pygame |
| Processing | NumPy, OpenCV, scikit-image, qimage2ndarray |
| Visualization | Matplotlib, numpy-stl, trimesh, pyrender, pyglet 1.4.10 |
| Storage | SQLite (`sqlite3`) |

## Project structure

| File | Responsibility |
| --- | --- |
| `MainWindow.py` | Main desktop application, acquisition, measurement and user interface workflows. |
| `Funciones.py` | Image and depth processing, curve generation, 3D models and rendering. |
| `Base_Datos.py` | SQLite connection, account and measurement-record management, historical queries. |
| `detect_hsv.py` | Utility for calibrating HSV color detection thresholds. |
| `mplwidget.py` | Embedded plot for the most recent depth measurement. |
| `mplwidget1.py` | Embedded comparison of depth profiles from three dates. |
| `mplwidget2.py` | Embedded comparison of measured angles from up to ten dates. |
| `mainWindow.ui` | Qt Designer interface definition. |
| `pyrender.rar` | Archived rendering-library customization used by the original implementation. |

The original documentation also references a local SQLite database named `personas` and a distribution archive named `FinalVersion.rar`. These are not assumed to be present in the current repository. UI icons, images and Qt resource files are included in the source tree.

## Reproducing the original environment

This repository preserves legacy research code. Python 2.7 is end of life, and a working installation cannot be guaranteed with current packages or operating systems.

- Use an isolated legacy environment with compatible Kinect hardware, drivers and Python bindings.
- The original setup used a modified PyQt5 binding for Python 2.7, referenced at [python-qt5](https://github.com/pyqt/python-qt5), and a customized pyrender library provided as `pyrender.rar`.
- Review `Base_Datos.py` for database initialization and use only synthetic test records. Do not expose identifiable participant data.
- After reconstructing the required environment, run `python MainWindow.py` from the repository root so the UI resources can be located.

A reproducible set of dependency versions and verified installation instructions are future work. Inspect archived third-party modifications before using them, and verify their licensing and compatibility.

## Research context and limitations

This is an academic engineering prototype, not a validated clinical diagnostic tool. Measurements depend on sensor placement, calibration, capture conditions and marker detection. Its accuracy and suitability for clinical decisions have not been established here. Use it for research and educational purposes with appropriate safeguards for any human-subject data.

## Roadmap

- Migrate compatible components from Python 2.7 to Python 3.
- Separate sensor acquisition, measurement algorithms, visualization and persistence.
- Document calibration procedures, measurement assumptions and reproducibility limits.
- Modernize the visualization stack and replace or isolate legacy hardware integrations.
- Add tests with synthetic or properly de-identified data.
- Review database security, privacy and third-party dependency licensing.

## Contributing and license

Suggestions related to computer vision, reproducibility, documentation and modernization are welcome through GitHub Issues. No explicit repository license is currently provided. Please obtain permission before reusing or redistributing the source or bundled third-party modifications.
