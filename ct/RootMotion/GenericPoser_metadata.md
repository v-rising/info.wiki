Type: RootMotion.FinalIK.GenericPoser:
	Base Class: 
		RootMotion.FinalIK.Poser

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.GenericPoser/Map

	Field: maps
		Type: RootMotion.FinalIK.GenericPoser/Map[]
		Offset in Defining Type: 0x50
		Has Default: False

	Method: AutoMapping:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CFC50
		Ram Offset 0x1850d0e50
		Virtual Method Slot: 7

	Method: InitiatePoser:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D0090
		Ram Offset 0x1850d1290
		Virtual Method Slot: 8

	Method: UpdatePoser:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D0120
		Ram Offset 0x1850d1320
		Virtual Method Slot: 9

	Method: FixPoserTransforms:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CFF60
		Ram Offset 0x1850d1160
		Virtual Method Slot: 10

	Method: StoreDefaultState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D00A0
		Ram Offset 0x1850d12a0
		Virtual Method Slot: 65535

	Method: GetTargetNamed:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x050CFFE0
		Ram Offset 0x1850d11e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: array
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D0230
		Ram Offset 0x1850d1430
		Virtual Method Slot: 65535
