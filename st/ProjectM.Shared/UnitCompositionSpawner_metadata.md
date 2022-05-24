Type: ProjectM.UnitCompositionSpawner:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: UnitCompositionId
		Type: ProjectM.UnitCompositionId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CurrentTimeRequirement
		Type: ProjectM.DayTimeSpan
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RespawnTime
		Type: System.Nullable`1<System.Double>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: RespawnTimeModifier
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxRespawnTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MinRespawnTime
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PositionSource
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: UptimeSettings
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x34
		Has Default: False

	Field: PlayerRange
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DestroyWhenAllDead
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: UseRandomSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x41
		Has Default: False

	Field: Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x42
		Has Default: False

	Field: CanSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x43
		Has Default: False

	Field: ForceDespawn
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Field: SpawnDelayFrom
		Type: ProjectM.DateDuration
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SpawnDelayTo
		Type: ProjectM.DateDuration
		Offset in Defining Type: 0x64
		Has Default: False

	Field: SpawnDelayTime
		Type: System.Double
		Offset in Defining Type: 0x80
		Has Default: False

	Field: SpawnProbability
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: CurrentSpawnProbability
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: WasDisabled
		Type: System.Boolean
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Guard
		Type: System.Boolean
		Offset in Defining Type: 0x91
		Has Default: False

	Field: SpawnTime
		Type: System.Double
		Offset in Defining Type: 0x98
		Has Default: False
