public void BeginStaticPreview(Rect r);

### Description
Begins a preview context to render to [Texture2D](https://docs.unity3d.com/ScriptReference/Texture2D.html).
Rect r defines the resolution of the texture, the X and Y properties are ignored and only Width and Height are used for the preview resolution.
Finish with [EndStaticPreview](PreviewRenderUtility.EndStaticPreview)

You can use `_previewRenderUtility.camera.backgroundColor` to change the background color of the scene. Note you need to set [`Camera.clearFlags`](https://docs.unity3d.com/ScriptReference/Camera-clearFlags.html) = [`CameraClearFlags.SolidColor`](https://docs.unity3d.com/ScriptReference/CameraClearFlags.SolidColor.html) and you need to set the color before calling `BeginStaticPreview`. If you do not set `Camera.clearFlags` it will be rendered as #686868.

### Example
```csharp
_previewRenderUtility.camera.backgroundColor = Color.red;
_previewRenderUtility.camera.clearFlags = CameraClearFlags.SolidColor;
_previewRenderUtility.BeginStaticPreview(new Rect(0, 0, 128, 128));
```