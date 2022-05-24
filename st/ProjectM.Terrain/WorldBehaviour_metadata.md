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
		File Offset 0x011F1440
		Ram Offset 0x1811f2040
		Virtual Method Slot: 65535

	Method: WarmupTerrain:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: warmupSceneSystem
			Type: ProjectM.SceneLoadSystem
			Default Value: 
	Method: SetupTerrain:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F14A0
		Ram Offset 0x1811f20a0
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
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F1660
		Ram Offset 0x1811f2260
		Virtual Method Slot: 65535
