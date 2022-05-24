Type: ProjectM.CastleStatModifiers:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: TickPeriod
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SafetyBoxLimit
		Type: System.Byte
		Offset in Defining Type: 0x4
		Has Default: False

	Field: VerminNestLimit
		Type: System.Byte
		Offset in Defining Type: 0x5
		Has Default: False

	Field: TombLimit
		Type: System.Byte
		Offset in Defining Type: 0x6
		Has Default: False

	Field: PylonPenalties
		Type: Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: FloorPenalties
		Type: Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: HeartLimits
		Type: Unity.Collections.FixedList64`1<ProjectM.HeartLevelLimit/StructData>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: CastleLimits
		Type: Unity.Collections.FixedList64`1<ProjectM.UserCastleLimit/StructData>
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FBE410
		Ram Offset 0x180fbf010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.CastleStatModifiers
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.CastleStatModifiers
		File Offset 0x00FBE140
		Ram Offset 0x180fbed40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: AppendToString:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FBDDA0
		Ram Offset 0x180fbe9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stringBuilder
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: prefix
			Type: System.String
			Default Value: 