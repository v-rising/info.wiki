Type: ProjectM.SpawnRegionAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.Shared.IChunkSummaryDataSource

	Static Field: EnableWithinPlayerDistance
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 50

	Field: SpawnTable
		Type: ProjectM.SpawnTableAsset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SpawnRegionColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AllowHundredPercentSpawnRate
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SpawnMode
		Type: ProjectM.SpawnDensityMode
		Offset in Defining Type: 0x34
		Has Default: False

	Field: SpawnDensity_FixedAmount
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: SpawnDensity_SpawnPointRatio
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01112FD0
		Ram Offset 0x181113bd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: TryConvertToSpawnGroup:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01113CB0
		Ram Offset 0x1811148b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 2:
			Name: spawnGroup
			Type: ProjectM.SpawnTableGroupData
			Default Value: 
		Parameter 3:
			Name: groupRatio
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: spawnGroupEntry
			Type: ProjectM.SpawnGroupBuffer
			Default Value: 
	Method: GetTargetActiveSpawnPointCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01113BD0
		Ram Offset 0x1811147d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnPointCount
			Type: System.Int32
			Default Value: 
	Method: ProjectM.Shared.IChunkSummaryDataSource.FillTree:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01114020
		Ram Offset 0x181114c20
		Virtual Method Slot: 65535
