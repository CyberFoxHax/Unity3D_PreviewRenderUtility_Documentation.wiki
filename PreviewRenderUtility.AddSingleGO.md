public void AddSingleGO(GameObject go);

### Description
Add GameObject "go" to virtual scene, removing it from the original scene. If your code fails anywhere between creating the instance and calling [`AddSingleGO`](PreviewRenderUtility.AddSingleGO) the GameObject will leak into the scene. Using [HideFlags](https://docs.unity3d.com/ScriptReference/HideFlags.html) can mitigate that.

---------------

public void AddSingleGO(GameObject go, bool instantiateAtZero);

### Description
OBSOLETE: AddSingleGO(GameObject go, bool instantiateAtZero) has been deprecated, use [`AddSingleGo(GameObject go)`](PreviewRenderUtility.AddSingleGO) instead. instantiateAtZero has no effect and is not supported.