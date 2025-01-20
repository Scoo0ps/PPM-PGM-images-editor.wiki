# Wiki: PGM and PPM Image File Editor in C

## Introduction
This project involves creating a command-line application in C that allows users to modify and manipulate image files in **PGM** (Portable GrayMap) and **PPM** (Portable PixMap) formats.

## Features
- **PGM and PPM Support**: Load, save, and process grayscale and color images.
- **Image Processing**:
  - Invert colors.
  - Convert PPM to grayscale.
  - Adjust brightness.
  - Resize and crop images.
  - Apply basic filters (e.g., blur, sharpen, edge detection).
- **Command-Line Interface**:
  ```bash
  ./image_editor -i input.ppm -o output.pgm -invert
  ```
- Compatible with standard images like **Lenna** like I did and adaptable to any valid PPM or PGM file.

## Technical Overview
- **File Formats**: Supports binary (`P5`, `P6`) PGM/PPM formats.
- **Modular Codebase**: Includes file parsing, image processing, and utility modules.
- **Error Handling**: Validates file integrity and format compliance.
- **Memory Management**: Efficient handling of dynamic memory for image data.


