PreviewRenderUtility
====================
*class in UnityEditor*

Description
-----------
Class used to render Assets to GUI or to Texture. Advanced version of 
[``AssetPreview.GetAssetPreview(GameObject)``](https://docs.unity3d.com/ScriptReference/AssetPreview.GetAssetPreview.html)

Remarks
-------
It's important to call ```PreviewRenderUtility.Cleanup()``` is essential to keep it working for long periods of time. The instances will accumelate across compilations and after you hit 64 instances the utility will stop working and you have to restart the editor to continue.