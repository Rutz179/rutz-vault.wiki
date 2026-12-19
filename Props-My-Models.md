# My models

**My models** puts your own 3D models in the drawer: no tile to make by hand, and each model gets a drawer picture and a map picture.

## Importing
1. Press the import button at the top of the drawer, or **My models** → **Import models**.
2. **Drop .glb or .gltf files here** (several at once is fine), **Choose files**, or **From Data**: pick a folder inside Foundry's Data and its models are listed.
3. Check each model:
   - **Name**, **Category**, **Tags**;
   - **Group**: models in the same group become designs of one card (**F** steps through them);
   - **Size**: squares across × down, read from the file; **Real size** goes back to what the file says;
   - **Upright**: a model that lies on its side is tipped 90° here.
4. Press the import button at the bottom. The files are uploaded to the folder shown under **Folder** (in Data; worlds can share one folder).

Then pick and place them under **My models** like any other prop.

## What can be shown
- `.glb` and `.gltf` (drop a `.gltf` together with its outside files).
- Not shown: Draco or Meshopt compressed files and KTX2 textures. Export again without compression.
- Rigged models show in their rest pose, animated ones show still, and shape keys show the base shape.
- Very big textures or triangle counts get a warning: they are heavy for everyone at the table.

## Managing
**Manage** lists the library: find by name or tag, sort, select several, change name, category, group and tags, **Duplicate** (another entry for the same file, with another name or size), **New pictures** and **Remove**.
Removing a model from the library leaves its file in the folder, and tiles already placed keep working.

Without this edition, a model can still be shown as a tile: [Props & 3D models](https://github.com/Rutz179/rutz-diorama/wiki/Props-and-3D-Models#your-own-3d-model-glb).
