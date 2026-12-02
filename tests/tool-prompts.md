# 实际出图指令与原图

以下是五次历史工具调用的完整 prompt 原文，共用参考底图 `inputs/site-perspective.png`，工具为 `image_gen__imagegen`。均为本会话执行的演练。学生本人开始录屏后另记轮次。几何偏差为目视观察，不能仅凭图判定偏差由某一句指令造成。

## T1-initial.png

[原图](../outputs/T1-initial.png) · 几何复核部分通过。前景一些小体块轮廓及间隙被重画。

```text
Execute spatial-view-render T1, using the attached Rhino site perspective as strict geometry and camera reference. Turn it into a neutral architectural presentation model, pale warm grey limestone and concrete surfaces, soft overcast diffuse daylight, white studio background. Match crop and exact camera and substrate outline, all low foreground blocks and their gaps, taller masses at right, all crossing narrow diagonal strips and their relative widths and overlaps. Keep roof slopes where present, remove only triangulation seams. Do not add vegetation, people, structures, windows, labels or alter geometry.
```

## T1-retest.png

[原图](../outputs/T1-retest.png) · 几何复核部分通过。部分间隙更容易辨认，局部屋面和轮廓仍有变化。

```text
spatial-view-render T1 retest: warm pale grey limestone and diffuse overcast daylight. Architectural presentation model. Make a restrained surface-only edit of the attached image. Lock camera, alignment, silhouette and all geometry. Visually trace every low foreground building footprint and maintain count, gaps and roof shapes; avoid merging adjacent blocks. Preserve the exact right tower silhouette, crossing location and width of the diagonal strips. Preserve foreground edge and corner. Keep plain white background. Add no geometry, vegetation, human figures, windows or labels. Retain edge cues if removing them would alter perceived geometry.
```

## T2-lighting.png

[原图](../outputs/T2-lighting.png) · 几何复核部分通过。明暗方向可辨，前景局部细节仍有变化。

```text
spatial-view-render T2: same warm pale grey limestone, change only lighting to soft directional daylight from upper left. Architectural presentation model. Make a restrained surface-only edit of the attached image. Lock camera, alignment, silhouette and all geometry. Visually trace every low foreground building footprint and maintain count, gaps and roof shapes; avoid merging adjacent blocks. Preserve the exact right tower silhouette, crossing location and width of the diagonal strips. Preserve foreground edge and corner. Keep plain white background. Add no geometry, vegetation, human figures, windows or labels. Retain edge cues if removing them would alter perceived geometry.
```

## T1-revised.png

[原图](../outputs/T1-revised.png) · 几何复核部分通过。前景正中局部屋面线条仍有差异。

```text
Execute spatial-view-render revision 8db15f0 T1. Edit the input Rhino screenshot as conservatively as possible: apply pale warm grey limestone on existing surfaces, white background. Diffuse soft overcast light, nearly shadowless. Treat input silhouettes as immutable. Keep the exact framing, camera, foreground slab tip, right tall mass, and both diagonal bands' crossing point, width and overlap. Trace and preserve every low block around the foreground center and bottom left, preserving individual footprints, roof edges and voids. Leave outlines visible when removing them would alter geometry. Do not reconstruct surfaces, redraw roofs, add a plinth, or add windows, people or plants. A subtle architectural clay render is preferred over any geometrical change.
```

## T2-revised.png

[原图](../outputs/T2-revised.png) · 几何复核部分通过。交叉处主斜带的边缘和宽度看起来有变化。

```text
Execute spatial-view-render revision 8db15f0 T2. Edit the input Rhino screenshot as conservatively as possible: apply pale warm grey limestone on existing surfaces, white background. Soft directional daylight from the upper left with restrained but clear shadows. Treat input silhouettes as immutable. Keep the exact framing, camera, foreground slab tip, right tall mass, and both diagonal bands' crossing point, width and overlap. Trace and preserve every low block around the foreground center and bottom left, preserving individual footprints, roof edges and voids. Leave outlines visible when removing them would alter geometry. Do not reconstruct surfaces, redraw roofs, add a plinth, or add windows, people or plants. A subtle architectural clay render is preferred over any geometrical change.
```
