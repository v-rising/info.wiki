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
		File Offset 0x0386A770
		Ram Offset 0x18386b370
		Virtual Method Slot: 65535

	Method: OnModifyOffset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0386A5F0
		Ram Offset 0x18386b1f0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAB8A0
		Ram Offset 0x180fac4a0
		Virtual Method Slot: 65535
