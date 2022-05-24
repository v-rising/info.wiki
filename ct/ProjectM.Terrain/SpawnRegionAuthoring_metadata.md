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
		File Offset 0x02A24470
		Ram Offset 0x182a25670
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
		File Offset 0x02A25150
		Ram Offset 0x182a26350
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
		File Offset 0x02A25070
		Ram Offset 0x182a26270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnPointCount
			Type: System.Int32
			Default Value: 
	Method: ProjectM.Shared.IChunkSummaryDataSource.FillTree:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A254C0
		Ram Offset 0x182a266c0
		Virtual Method Slot: 65535
