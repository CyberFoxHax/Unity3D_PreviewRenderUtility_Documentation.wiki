public void BeginPreview(Rect r, GUIStyle previewBackground);

### Description
Begin rendering context. Rect X and Y is ignored and only size is used for preview resolution.

### Example
```csharp
_previewRenderUtility.BeginPreview(new Rect(0, 0, 128, 128), GUIStyle.none);
```

### Doc TBA
Verify previewBackground whether works parameters or not.