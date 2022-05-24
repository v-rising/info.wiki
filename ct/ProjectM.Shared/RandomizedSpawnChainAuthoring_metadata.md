Type: ProjectM.RandomizedSpawnChainAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ITileSnappable
		ProjectM.Shared.IChunkSummaryDataSource
		ProjectM.INonStaticSpawnedInRuntime

	Field: DefaultConfiguration
		Type: ProjectM.RandomizedSpawnChainSettingsAuthoring
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BD14C0
		Ram Offset 0x182bd26c0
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
	Method: TryGetTileSnappingSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BD1620
		Ram Offset 0x182bd2820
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
