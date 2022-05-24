Type: RootMotion.FinalIK.Inertia:
	Base Class: 
		RootMotion.FinalIK.OffsetModifier

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.Inertia/Body

	Field: bodies
		Type: RootMotion.FinalIK.Inertia/Body[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: limits
		Type: RootMotion.FinalIK.OffsetModifier/OffsetLimits[]
		Offset in Defining Type: 0x38
		Has Default: False

	Method: ResetBodies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE0470
		Ram Offset 0x184fe1670
		Virtual Method Slot: 65535

	Method: OnModifyOffset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04FE02F0
		Ram Offset 0x184fe14f0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF08A0
		Ram Offset 0x181df1aa0
		Virtual Method Slot: 65535
