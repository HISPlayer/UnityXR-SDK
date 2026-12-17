# Stereoscopic Video

HISPlayer SDK supports stereoscopic Side-By-Side (Left/Right) and Top/Bottom video rendering. **MV-HEVC** video codec is also supported with maximum resolution 1080p for smooth playback. 

## External Surface Render Mode
In the HISPlayer multistream properties, set the **XR Layer Stereo Mode** option to **None**, **Left Right**, or **Top Bottom**, depending on your stereoscopic video format.

<p align="center">
  <img width="548" height="327" alt="image" src="https://github.com/user-attachments/assets/e4bfc80f-9fe9-40be-818d-fc6a5fd013c3" />
</p>

A stereo layer uses two composition order values: the **Order** value and the next one. Keep the next value free (see [Render Modes](./rendermodes.md)).

**MV-HEVC** works with the **External Surface** render mode and **Left Right** only.

**Aspect ratio:** `GetVideoWidth()` and `GetVideoHeight()` return the size of the whole frame, but the screen shows one eye. With **Match Video Aspect**, the SDK uses the aspect of one eye: half of the width for **Left Right**, half of the height for **Top Bottom**. Use the same rule if you compute the size of the screen yourself.

## Material / RenderTexture / RawImage Render Mode
Use **Material** or **RenderTexture** Render Mode in HISPlayer multistream properties, after creating your RenderTexture and Material, please attach **HISPlayerStereoscopicShader** shader to your Material.

Set the 3D Layout option to **Left Right** or **Top Bottom** depending on your stereoscopic video format.

<p align="center">
  <img width="70%" alt="image" src="https://github.com/user-attachments/assets/04e2dbdf-d102-4e42-b0f6-acb50799444e">
</p>

If you use **RawImage** Render Mode, please attach the Material with HISPlayerStereoscopicShader above to the material attribute of the RawImage component.

<p align="center">
  <img width="70%" alt="image" src="https://github.com/user-attachments/assets/29d98b03-edc3-4008-8ba5-19109e2fc150">
</p>
