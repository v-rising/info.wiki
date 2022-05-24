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
		File Offset 0x029D6FA0
		Ram Offset 0x1829d81a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enableConvertOnDemand
			Type: System.Boolean
			Default Value: 
	Method: CopyConvertedPrefabsIntoTargetWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D7370
		Ram Offset 0x1829d8570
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
		File Offset 0x029D7310
		Ram Offset 0x1829d8510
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
		File Offset 0x029D72B0
		Ram Offset 0x1829d84b0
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
		File Offset 0x029D74C0
		Ram Offset 0x1829d86c0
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
		File Offset 0x029D7660
		Ram Offset 0x1829d8860
		Virtual Method Slot: 65535
