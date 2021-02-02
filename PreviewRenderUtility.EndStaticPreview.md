public Texture2D EndStaticPreview();

### Description
Closes the context and returns the Texture2D.

### Example
```csharp
_outputTexture = _previewRenderUtility.EndStaticPreview();
GUI.DrawTexture(new Rect(0,0, 300, 300), _outputTexture);
```