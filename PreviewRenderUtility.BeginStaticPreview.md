public void BeginStaticPreview(Rect r);

### Description
Begins a preview context to render to Texture2D.
Rect r defines the resolution of the texture, the X and Y properties of Rect is ignored.
Finish with [EndStaticPreview](PreviewRenderUtility.EndStaticPreview)

### Example
```csharp
_previewRenderUtility.BeginStaticPreview(new Rect(0, 0, 128, 128));
```