public Texture EndPreview();

### Description
CLoses the context and returns the [RenderTexture](https://docs.unity3d.com/ScriptReference/RenderTexture.html)
. This Texture is meant for constant repaint real-time rendering.

If you want to render out a static image look at [EndStaticPreview](PreviewRenderUtility.EndStaticPreview) instead of trying to copy the RenderTexture.

### Example
```csharp
_outputTexture = _previewRenderUtility.EndPreview();
GUI.DrawTexture(new Rect(0,0, 300, 300), _outputTexture);
```