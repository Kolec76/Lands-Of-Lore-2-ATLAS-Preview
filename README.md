# Lands-Of-Lore-2-ATLAS-Preview
Texture viewer and PCX extractor for Lands of Lore 2
# Lands of Lore 2 ATLAS Preview v1.0

A high-performance reverse-engineered asset viewer and extractor for **Lands of Lore 2: Guardians of Destiny** (1997) by Westwood Studios. This tool allows modders and gaming enthusiasts to scan, preview, and extract 256-color level textures (`.TEX`) directly from the game files.

## 🌟 Key Features

* **Ultra-Fast Signature Scanner**: Uses an optimized `std::map` lookup system to parse the 56-byte entry tables and find headers in milliseconds, preventing UI freezes.
* **VGA 6-bit to 8-bit Color Correction**: Automatically recalibrates the original 6-bit DOS VGA color palette (`0-63`) to modern 8-bit RGB (`0-255`), ensuring exported images have perfect brightness and vibrance.
* **Flawless PCX RLE Encoder**: Includes a custom-written run-length encoding (RLE) packer built strictly according to official PCX specifications.
* **VCL-Based Preview**: Interactive UI with list filtering by texture sizes (`64x64`, `128x128`, etc.) and an automatic Hex viewer dump for data analysis.
* **Vertical Axis Fix**: Corrects the inverted vertical orientation (`ScanLine` coordinate flip) typical for older Westwood rendering engines.

## 🚀 How to Use

1. Run **Lands of Lore 2 ATLAS Preview.exe**.
2. Click the main button to browse and open any game `.TEX` file (e.g., from `DAT` or `SPHERE1` folders).
3. Filter the texture list using the drop-down menu if you want to inspect specific dimensions.
4. Select any item from the list to view its real-time visual preview and hex data.
5. Click the export button to save the selected tile as a perfectly lit, uncompressed `.PCX` image compatible with modern viewers like XnView.

## ⚙️ Technical Background

The tool targets uncompressed byte streams in the texture banks, tracking block signatures such as `0x00A9` (`A9 00`), `0x00C7`, and `0x004D`. By dynamically calculating sizes based on safe memory offsets rather than fixed strides, it remains stable even when encountering irregular block dimensions.

---
*Created for the retro gaming & reverse engineering community.*
