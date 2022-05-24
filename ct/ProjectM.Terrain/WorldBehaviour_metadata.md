Type: ProjectM.Terrain.WorldBehaviour:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: WorldDataAuthoringSubScene
		Type: Unity.Scenes.SubScene
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WorldDataAuthoring
		Type: ProjectM.WeakAssetReference`1<ProjectM.Terrain.WorldDataAuthoring>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SceneTemplatePrefab
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HideSubScenes
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: GetWorldAssetInEditor:
		Accessibility: Public
		Return Type: ProjectM.Terrain.WorldAsset
		File Offset 0x02B22280
		Ram Offset 0x182b23480
		Virtual Method Slot: 65535

	Method: WarmupTerrain:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: warmupSceneSystem
			Type: ProjectM.SceneLoadSystem
			Default Value: 
	Method: SetupTerrain:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B222E0
		Ram Offset 0x182b234e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: loadToTargetWorld
			Type: ProjectM.LoadToTargetWorld
			Default Value: 
		Parameter 2:
			Name: loadViaSubScene
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: blockOnLoad
			Type: System.Boolean
			Default Value: False
	Method: get_EditorWorld:
		Accessibility: Public
		Return Type: ProjectM.Terrain.Editor.EditorWorld
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B224A0
		Ram Offset 0x182b236a0
		Virtual Method Slot: 65535
