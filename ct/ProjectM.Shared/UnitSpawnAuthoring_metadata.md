Type: ProjectM.UnitSpawnAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.Shared.IChunkSummaryDataSource

	Nested Types:
		ProjectM.UnitSpawnAuthoring/UnitSpawnType
		ProjectM.UnitSpawnAuthoring/UnitSpawnPattern
		ProjectM.UnitSpawnAuthoring/UnitDefaultAIState

	Field: UnitCompositionPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.UnitCompositionAuthoring>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SingleSpawnPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SpawnType
		Type: ProjectM.UnitSpawnAuthoring/UnitSpawnType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SpawnPattern
		Type: ProjectM.UnitSpawnAuthoring/UnitSpawnPattern
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: DefaultAIState
		Type: ProjectM.UnitSpawnAuthoring/UnitDefaultAIState
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RespawnTimeModifier
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Formation
		Type: ProjectM.UnitFormationAuthoring
		Offset in Defining Type: 0x38
		Has Default: False

	Field: PatrolPath
		Type: ProjectM.PathAuthoring
		Offset in Defining Type: 0x40
		Has Default: False

	Field: PatrolType
		Type: ProjectM.PatrolType
		Offset in Defining Type: 0x48
		Has Default: False

	Field: PatrolSpeed
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: PatrolSpeedSetting
		Type: ProjectM.PatrolSpeedSettings
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ActivePlayerRangeSetting
		Type: ProjectM.PlayerProximitySettings
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TimeRequirement
		Type: ProjectM.DayTimeSpanSettings
		Offset in Defining Type: 0x70
		Has Default: False

	Field: RandomSpawnDelay
		Type: ProjectM.DateDelaySetting
		Offset in Defining Type: 0x78
		Has Default: False

	Field: UnitUptimeSettings
		Type: ProjectM.UnitUptimeSettings
		Offset in Defining Type: 0x80
		Has Default: False

	Field: VBloodMapIcon
		Type: ProjectM.MapIconAuthoring
		Offset in Defining Type: 0x88
		Has Default: False

	Field: SpawnProbabilitySetting
		Type: ProjectM.SpawnProbabilitySettings
		Offset in Defining Type: 0x90
		Has Default: False

	Field: SpawnProbability
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027DEBE0
		Ram Offset 0x1827dfde0
		Virtual Method Slot: 6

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
	Method: ProjectM.Shared.IChunkSummaryDataSource.FillTree:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027DEC30
		Ram Offset 0x1827dfe30
		Virtual Method Slot: 65535
