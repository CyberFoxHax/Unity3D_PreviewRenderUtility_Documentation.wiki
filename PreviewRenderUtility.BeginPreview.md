public void BeginPreview(Rect r, GUIStyle previewBackground);

### Description
Begin rendering context. Rect X and Y is ignored and only Width and Height is used for preview resolution. Finish with [EndPreview](PreviewRenderUtility.EndPreview)

This is the RenderTexture context. If you want a static Texture2D. See [BeginStaticPreview](PreviewRenderUtility.BeginStaticPreview)

You can use `_previewRenderUtility.camera.backgroundColor` to change the background color of the scene. Note, you need to set the backgroundColor before calling `BeginPreview`.

### Example
```csharp
_previewRenderUtility.BeginPreview(new Rect(0, 0, 128, 128), GUIStyle.none);
```

### Doc TBA
Verify previewBackground whether works parameters or not.