Type: ProjectM.Terrain.WorldEditorUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetCustomSpawnChunk:
		Accessibility: Public
		Return Type: System.Nullable`1<Unity.Mathematics.int2>
		File Offset 0x00E9E2E0
		Ram Offset 0x180e9eee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: scene
			Type: UnityEngine.SceneManagement.Scene
			Default Value: 
	Method: SetCustomSpawnChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: scene
			Type: UnityEngine.SceneManagement.Scene
			Default Value: 
		Parameter 1:
			Name: customSpawnChunk
			Type: System.Nullable`1<Unity.Mathematics.int2>
			Default Value: 
	Method: TryFindEditorSpawnChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011F2610
		Ram Offset 0x1811f3210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: scene
			Type: UnityEngine.SceneManagement.Scene
			Default Value: 
		Parameter 1:
			Name: worldAsset
			Type: ProjectM.WeakAssetReference`1<ProjectM.Terrain.WorldAsset>
			Default Value: 
		Parameter 2:
			Name: customSpawnChunk
			Type: ProjectM.Terrain.EditorSpawnChunk
			Default Value: 