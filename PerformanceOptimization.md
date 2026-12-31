## Performance Optimizations

> ### If you are experiencing performance issues, try the following steps

- Look up how to increase **Shader Cache Size** on your device, set it to 10 GB or more.

- [Use Lossless Scaling](https://store.steampowered.com/app/993090/Lossless_Scaling/) to upscale and/or generate frames.

- **Reduce view distance** — Or increase it, helps with stuttering for some people especially if you have more RAM.

- **Disable SSGI shaders** — press `F2` in-game to open the post-processing menu and turn them off (send them to the left pane).
  
  Further try disabling ScreenSpaceShadows_Interior, SSAO and HBAO.   
  
  **DON'T completely disable post-processing** through the Settings->Video menu as that will break some quest mods that rely on it.

- **Reduce shadow distance and resolution** —  
  `Tools → Tools Plugins → OpenmwPlayer → OpenmwPlayer → Settings.cfg → Shadows`.
  
  `maximum shadow map distance` — try **4000**   
  
  `shadow map resolution` — try **1024**

- **Disable normal maps** —  
`Tools → Tools Plugins → OpenmwPlayer → OpenmwPlayer → Settings.cfg → Shaders`

  Disable both `auto use object normal maps` and `auto use terrain normal maps`.

- **Reduce grass/groundcover** —  
  You can reduce groundcover density by going to -  
  `Tools → Tools Plugins → OpenmwPlayer → OpenmwPlayer → Settings.cfg → Groundcover`  
  
  Adjust the values to your liking, reducing density and rendering distance should help.

- **Disable grass/groundcover** —  
  `Tools → Tools Plugins → OpenmwPlayer → OpenmwPlayer → Groundcover`
  
  All the active groundcover plugins are at around the top of the loadorder, disable as needed.
  
  If disabling any groundcover mod, also disable `groundcover.omwaddon` from the same *OpenmwPlayer → Groundcover list*  and `deleted_groundcover.omwaddon` in the plugin load order if they are included.

- **Install [LOD Meshes](https://www.nexusmods.com/morrowind/mods/59714)**.   
    Vanilla Data, MOP Data, TR Data, Project Atlas Data are all supported.   
    Keep it right under **Project Atlas Meshes** in the load order.

- **Install [Distant Land Billboard Meshes](https://www.nexusmods.com/morrowind/mods/60612)**   
    Load order position doesn't matter.  
    Both this and the above LOD meshes are more-so to help with performance when playing with higher view distance values.

---
