# Stardew Sprite Studio — prototype
Open index.html or publish these files at the root of a GitHub repository, then Settings > Pages > Deploy from a branch > main / root. Import the nine original sheets using the file picker. Assets stay in browser memory; reimport after reopening. Select a body and enable layers individually. Crop and destination controls allow manual calibration; direction offsets are provisional, not a validated Stardew atlas mapping. Left is mirrored right by default. Disable body for overlays. Export four static 16x32 cells. Project JSON stores settings and pixel edits, not source images. Animation, automatic atlas indexing, skin recoloring and mod pack export are not implemented. No dependencies or server required. Original assets are not included in the repository ZIP.

Version 0.2: linked edits across all four static directions. Choose same pixel position, mirrored left/right, or exact matching color replacement (single click, ignores transparent source). Fill in position modes fills connected regions separately. Edits affect composite pixels, not source layers. Undo reverses linked strokes together. Animation scopes remain pending.

Version 0.2.1: manually assign renamed imports to asset roles.

Version 0.3: local IndexedDB asset persistence, clear-library control, thumbnail atlas browsing, adjusted hat offset preset, mobile controls. Galleries use provisional atlas block assumptions, particularly pants; they are not a verified complete game item index. Manual calibration remains available. Static four-frame composite editing and exports are retained. Walking animations, independent pixel edits per layer and skin palette mapping are not implemented. Browser storage may be cleared by the browser. No game assets included.

Version 0.3.1: combined hair gallery, numbered choices, no-hair option, per-direction offsets, provisional shirt offset raised two pixels. Existing IndexedDB retained. Full directional atlas calibration remains pending.
