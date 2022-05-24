Type: ProjectM.CritterGroup:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: BaseCritterGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FleeSoundGuid
		Type: Stunlock.Fmod.FmodEventGuid
		Offset in Defining Type: 0x4
		Has Default: False

	Field: MinMaxCritters
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ResetZoneRadius
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ActivationZoneRadius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: EscapeZoneRadius
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: SpawnZoneRadius
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaxAliveTime
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: CurrentAliveTime
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: NumCritters
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: InnerActiveSphere
		Type: ProjectM.CritterSphere
		Offset in Defining Type: 0x38
		Has Default: False

	Field: State
		Type: ProjectM.CritterGroupState
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: IsTemporary
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: HasFleeSoundEvent
		Type: System.Boolean
		Offset in Defining Type: 0x41
		Has Default: False
