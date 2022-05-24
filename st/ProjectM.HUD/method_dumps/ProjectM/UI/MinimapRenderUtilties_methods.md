Type: MinimapRenderUtilties


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MinimapRenderUtilties
	static System.Void RenderMinimapFromLevelGeometry(System.Int32 tileSize)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MinimapRenderUtilties
	static UnityEngine.Texture2D RenderMinimapTexture(System.Int32 tileSize, UnityEngine.Matrix4x4& viewProjectionMatrixResult, UnityEngine.SceneManagement.Scene activeScene)
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()
		System.Int64 local4 = 0x800
		ulong local5 = 0
		System.Int32 4 = 4

		texture2D..ctor(local4, local4, 4, local5) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain)
		ulong local7 = 0

		texture2D.filterMode = local7
		System.Int64 local8 = 0x400000
		UnityEngine.Color32[] local9 = new UnityEngine.Color32[4194304]
		ulong local10 = 0
		local10 += local8
		local10 += 

		[instruction error - managed method being called is null]
		System.Int32 0 = 0
		local10 += 1
		local9[0] = local10
		local10 += 1
		local10 += 2048

		texture2D.SetPixels32(local9) //(Color32[] colors)

		texture2D.Apply()
		ulong local17 = 0

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.Rotate()

		UnityEngine.Matrix4x4 matrix4x42 = UnityEngine.Matrix4x4.Scale()

		UnityEngine.Matrix4x4 matrix4x43 = UnityEngine.Matrix4x4.op_Multiply()
		ulong local38 = 0

		UnityEngine.Matrix4x4 matrix4x44 = UnityEngine.Matrix4x4.Ortho()

		UnityEngine.Matrix4x4 matrix4x45 = UnityEngine.Matrix4x4.op_Multiply()
		System.Single single = matrix4x45.m01
		System.Single single2 = matrix4x45.m02
		System.Single single3 = matrix4x45.m03
		viewProjectionMatrixResult.m00 = constant37
		viewProjectionMatrixResult.m01 = single
		viewProjectionMatrixResult.m02 = single2
		viewProjectionMatrixResult.m03 = single3
		return texture2D
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MinimapRenderUtilties
	static ProjectM.UI.MiniMapTextureData/TextureData GetCurrentSceneMinimapTextureData()
		ulong local0 = 0
		return local0


