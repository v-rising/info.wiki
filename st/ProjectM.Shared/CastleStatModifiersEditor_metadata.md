Type: ProjectM.CastleStatModifiersEditor:
	Base Class: 
		System.Object

	Interfaces:
		System.ICloneable

	Field: TickPeriod
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DamageResistance
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: SafetyBoxLimit
		Type: System.Byte
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TombLimit
		Type: System.Byte
		Offset in Defining Type: 0x19
		Has Default: False

	Field: VerminNestLimit
		Type: System.Byte
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: PylonPenalties
		Type: ProjectM.RangePenalties
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FloorPenalties
		Type: ProjectM.RangePenalties
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HeartLimits
		Type: ProjectM.HeartLimits
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CastleLimit
		Type: System.Byte
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Clone:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00FBDBB0
		Ram Offset 0x180fbe7b0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
