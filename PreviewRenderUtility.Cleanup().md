Description
-----------
Call this function to avoid memory leaks. You should call it on OnDisable() and before overwriting a new one.

Example
-------
    private PreviewRenderUtility _previewRenderUtility;
    private void OnEnable() {
        if (_previewRenderUtility != null)
            _previewRenderUtility.Cleanup();
        _previewRenderUtility = new PreviewRenderUtility(true);
    }
    private void OnDisable(){
        _previewRenderUtility.Cleanup();
        _previewRenderUtility = null;
    }