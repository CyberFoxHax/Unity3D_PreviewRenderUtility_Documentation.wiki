public Texture EndPreview();

### Description
Renders out the preview image and returns the RenderTexture. The Texture is shared and meant for realtime rendering. 

If you want to render out a static image look at [EndStaticPreview](PreviewRenderUtility.EndStaticPreview) or copy the RenderTexture pixels to another texture.

### Example
```csharp
_outputTexture = _previewRenderUtility.EndPreview();
GUI.DrawTexture(new Rect(0,0, 300, 300), _outputTexture);
```