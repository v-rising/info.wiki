Type: ProjectM.GameDataBootstrap:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.GameDataBootstrap/NonConvertedPrefabTag

	Field: GameDataSubScenes
		Type: System.Collections.Generic.List`1<Unity.Scenes.SubScene>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: ConvertIntoPrefabWorldWithoutSubScenes:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x04B19B90
		Ram Offset 0x184b1a790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enableConvertOnDemand
			Type: System.Boolean
			Default Value: 
	Method: CopyConvertedPrefabsIntoTargetWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B19F60
		Ram Offset 0x184b1ab60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabConversionWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: targetWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 2:
			Name: simulatedLoadToWorld
			Type: System.Nullable`1<ProjectM.LoadToTargetWorld>
			Default Value: 
	Method: ConvertWithoutSubScenes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B19F00
		Ram Offset 0x184b1ab00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: enableConvertOnDemand
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: runPostProcessingAndMoveEntities
			Type: System.Boolean
			Default Value: 
	Method: ConvertWithoutSubScenes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B19EA0
		Ram Offset 0x184b1aaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: conversionPrefab
			Type: ProjectM.WeakAssetReference`1<UnityEngine.GameObject>
			Default Value: 
	Method: WarmupSubScenes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1A0B0
		Ram Offset 0x184b1acb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: waitForSceneLoadSystem
			Type: ProjectM.SceneLoadSystem
			Default Value: 
		Parameter 1:
			Name: useSubscenes
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1A250
		Ram Offset 0x184b1ae50
		Virtual Method Slot: 65535
