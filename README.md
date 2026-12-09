# Blender Cloud Renderer for Students (Google Colab)

Free cloud GPU rendering for students without high-end PCs—powered by Google Colab + Google Drive, with simple dropdowns and no coding required.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidmensah23/3dcloudrenderer/blob/main/Blender_Cloud_Render.ipynb)

Direct Colab link to share with students:
`https://colab.research.google.com/github/davidmensah23/3dcloudrenderer/blob/main/Blender_Cloud_Render.ipynb`

---

## How Students Use It (4 Steps)

### 1. Prepare Your `.blend` File on Your Laptop
- Make sure your scene has an **active Camera**.
- Click **File → External Data → Pack Resources**, then save (`Ctrl+S`).
  > **Why?** Packing embeds all textures and HDRIs inside the `.blend` file so nothing renders bright pink in the cloud.

### 2. Upload to Google Drive
- Open [Google Drive](https://drive.google.com) and create a folder named **`BlenderRender`** in **My Drive** (`My Drive / BlenderRender`).
- Upload your `.blend` file into `My Drive / BlenderRender`.

### 3. Open the Notebook & Enable GPU
- Click the **Open in Colab** link (or open `Blender_Cloud_Render.ipynb` in Colab).
- In the top menu, click **Runtime → Change runtime type → T4 GPU → Save**.
- *(Optional)* Click **File → Save a copy in Drive** to keep your own personal copy.

### 4. Choose Settings & Render
- Run **Step 1** to connect your Google Drive and verify the GPU.
- In **Step 2**, pick your **Blender version** (`5.2`, `4.5`, `4.2`, or `3.6`), leave `blend_filename` as `AUTO` (it automatically picks the newest file in `MyDrive/BlenderRender`), choose **Still Image** or **Animation**, and select a quality preset.
- Run **Step 3** (installs Blender) and **Step 4** (renders and saves straight to `My Drive / BlenderRender / outputs / <your_project>/`).

---

## Good to Know
- **Disconnect / Timeout Safe:** Animation frames save one-by-one to Google Drive (`frame_0001.png`, `frame_0002.png`, ...). If Colab disconnects halfway through, re-run the cells and it automatically skips already-rendered frames and picks up where it left off.
- **Multiple Cameras:** In **Step 2**, choose `Active Camera Only`, `All Cameras in Scene` (renders each camera to its own image/MP4), or `Specific Camera (by Name)` and enter the camera name (if mistyped or missing, Step 4 lists all cameras found in your scene).
- **Custom Frame Ranges:** Leave `use_scene_frame_range` checked to use the frame/range saved inside your `.blend`, or uncheck it to render specific frames.
- **For Maya Students (Future Workaround):** Autodesk Maya cannot run directly on free Colab due to licensing, so Maya students can export scenes via **USD / Alembic / FBX** into Blender to render with Cycles on Colab.
