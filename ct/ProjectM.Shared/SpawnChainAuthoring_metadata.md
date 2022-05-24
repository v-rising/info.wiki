Type: ProjectM.SpawnChainAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ITileSnappable
		ProjectM.Shared.IChunkSummaryDataSource
		ProjectM.INonStaticSpawnedInRuntime

	Nested Types:
		ProjectM.SpawnChainAuthoring/ChildPrefabArray
		ProjectM.SpawnChainAuthoring/ChildPrefabBinding

	Static Field: GlobalTransitionAttemptCooldown
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 100

	Field: SpawnChainAsset
		Type: ProjectM.SpawnChainAsset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ChainConfiguration
		Type: ProjectM.SharedSpawnChainConfiguration
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ChildPrefabBindings
		Type: ProjectM.SpawnChainAuthoring/ChildPrefabArray
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B7280
		Ram Offset 0x1822b8480
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstEntityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: TryGetAutoChainConfig:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x022B91E0
		Ram Offset 0x1822ba3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chainElement
			Type: ProjectM.SpawnChainAssetElement
			Default Value: 
		Parameter 1:
			Name: transitionData
			Type: ProjectM.SharedSpawnChainConfiguration/AutoChainTransition
			Default Value: 
	Method: TryConvertAutoChainData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022B8EE0
		Ram Offset 0x1822ba0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transitionData
			Type: ProjectM.SharedSpawnChainConfiguration/AutoChainTransition
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.AutoChainTransitionConstants
			Default Value: 
	Method: IsValidChild:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022B8D20
		Ram Offset 0x1822b9f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: child
			Type: ProjectM.SpawnChainAuthoring/ChildPrefabBinding
			Default Value: 
		Parameter 1:
			Name: logErrors
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: nativeElementName
			Type: ProjectM.SpawnChainData/ElementName
			Default Value: 
	Method: GetConfigurationForChild:
		Accessibility: Private
		Return Type: ProjectM.SpawnChainAssetElement
		File Offset 0x022B8920
		Ram Offset 0x1822b9b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnChainChild
			Type: ProjectM.SpawnChainAuthoring/ChildPrefabBinding
			Default Value: 
	Method: GetMainElement:
		Accessibility: Public
		Return Type: ProjectM.SpawnChainAssetElement
		File Offset 0x022B8A60
		Ram Offset 0x1822b9c60
		Virtual Method Slot: 65535

	Method: GetVisualElement:
		Accessibility: Public
		Return Type: ProjectM.SpawnChainAssetElement
		File Offset 0x022B8C50
		Ram Offset 0x1822b9e50
		Virtual Method Slot: 65535

	Method: GetTileSettingsElement:
		Accessibility: Public
		Return Type: ProjectM.SpawnChainAssetElement
		File Offset 0x022B8B80
		Ram Offset 0x1822b9d80
		Virtual Method Slot: 65535

	Method: TryGetTileSnappingSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022B9390
		Ram Offset 0x1822ba590
		Virtual Method Slot: 7

		Parameter 0:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 1:
			Name: snapType
			Type: ProjectM.TileSnapType
			Default Value: 
		Parameter 2:
			Name: heightPlacementConfig
			Type: System.Nullable`1<ProjectM.HeightPlacementConfig>
			Default Value: 
	Method: ProjectM.Shared.IChunkSummaryDataSource.FillTree:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 8

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
