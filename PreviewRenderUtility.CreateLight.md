public static CreateLight();

### Description
Creates a new light object and returns the GameObject use with [`AddSingleGO`](PreviewRenderUtility.AddSingleGO)

This method is also used to create the default lights.

### Example
```csharp
var light = PreviewRenderUtility.CreateLight();
_previewRenderUtility.AddSingleGO(light);
```


Internally it looks like this:

```csharp
protected static GameObject CreateLight() {
    GameObject lightGO = EditorUtility.CreateGameObjectWithHideFlags("PreRenderLight", HideFlags.HideAndDontSave, typeof(Light));
    var light = lightGO.GetComponent<Light>();
    light.type = LightType.Directional;
    light.intensity = 1.0f;
    light.enabled = false;
    return lightGO;
}
```
[Source](https://github.com/Unity-Technologies/UnityCsReference/blob/61f92bd79ae862c4465d35270f9d1d57befd1761/Editor/Mono/Inspector/PreviewRenderUtility.cs#L481)
