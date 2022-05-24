Type: ProjectM.Pylonstation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CurrentRecipeGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Progress
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SpeedModifier
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: FloorCount
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: PylonCount
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ServantCount
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Level
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BurnRate
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MinutesRemaining
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FuelAmount
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: FuelPercentage
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TombCount
		Type: System.Byte
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: NestCount
		Type: System.Byte
		Offset in Defining Type: 0x2D
		Has Default: False

	Field: SafetyBoxCount
		Type: System.Byte
		Offset in Defining Type: 0x2E
		Has Default: False

	Field: SlotsPerLevel
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ActiveSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x34
		Has Default: False

	Field: InactiveSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ActiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: InactiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x44
		Has Default: False

	Field: ClaimGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: LevelUpGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x50
		Has Default: False

	Field: DestroyGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x54
		Has Default: False

	Field: State
		Type: ProjectM.PylonstationState
		Offset in Defining Type: 0x58
		Has Default: False

	Field: IsWorking
		Type: System.Boolean
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: ChangedStateThisFrame
		Type: System.Boolean
		Offset in Defining Type: 0x5D
		Has Default: False

	Method: get_IsProcessing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BD1000
		Ram Offset 0x182bd2200
		Virtual Method Slot: 65535
