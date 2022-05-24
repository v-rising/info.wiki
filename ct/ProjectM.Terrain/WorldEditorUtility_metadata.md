Type: ProjectM.Terrain.WorldEditorUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetCustomSpawnChunk:
		Accessibility: Public
		Return Type: System.Nullable`1<Unity.Mathematics.int2>
		File Offset 0x027D5990
		Ram Offset 0x1827d6b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: scene
			Type: UnityEngine.SceneManagement.Scene
			Default Value: 
	Method: SetCustomSpawnChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x02B23450
		Ram Offset 0x182b24650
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