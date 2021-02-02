public void BeginStaticPreview(Rect r);

### Description
Begins a preview context to render to Texture2D.
Rect r defines the resolution of the texture, the X and Y properties are ignored and only Width and Height are used for the preview resolution.
Finish with [EndStaticPreview](PreviewRenderUtility.EndStaticPreview)

`_previewRenderUtility.camera.backgroundColor` has no effect in this context. Alternative method to set backgroundColor would be add a colored plane to your scene.

### Example
```csharp
_previewRenderUtility.BeginStaticPreview(new Rect(0, 0, 128, 128));
```