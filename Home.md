# **Artal**
### A .PSD parsing library for LÖVE
Core library: artal.lua

Purpose is to load the binary data of a .PSD file into LÖVE.
- ImageData for the layers.
- Names.
- Blendmodes.
- Clipping mode.
- Structure, folder / image.

### API: --fix
artal = require("artal.lua") -- Load Library

- artal.newPSD(FileName or FileData) -- full structure with ImageData.
- artal.newPSD(FileName or FileData, "info") -- full structure without ImageData.
- artal.newPSD(FileName or FileData, Layer number) -- ImageData, "Offset X" and "Offset Y" for the specified layer number, nil if the layer is empty / folder.
- artal.newPSD(FileName or FileData, "composed") -- ImageData of the composed image as it's stored in the psd file itself. Note that Photoshop has an slightly erroneous implementation composing the alpha into the composed image. So images without a fully covered background will be slightly blended with white.

### Structure: --fix
show structure here

### Rendering: --fix
Flattening: 
Clipping layers: 
Blendmodes implemented: Alpha, Multiply, Screen and Overlay.

### Restructure: --fix
Small library to restructure/load layers.

### Table structure: --fix
Small library to serialize a table to a string, so you can easily inspect the structure of artal.newPSD() return table or to verify your own tables.

### Generate shader: --fix
Small library to generate shaders for blend and clipping layers.

### Sample code:
