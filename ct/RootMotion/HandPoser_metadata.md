Type: RootMotion.FinalIK.HandPoser:
	Base Class: 
		RootMotion.FinalIK.Poser

	Interfaces:

	Field: children
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _poseRoot
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x58
		Has Default: False

	Field: poseChildren
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: defaultLocalPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: defaultLocalRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x70
		Has Default: False

	Method: AutoMapping:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D9400
		Ram Offset 0x1850da600
		Virtual Method Slot: 7

	Method: InitiatePoser:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D9620
		Ram Offset 0x1850da820
		Virtual Method Slot: 8

	Method: FixPoserTransforms:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D94D0
		Ram Offset 0x1850da6d0
		Virtual Method Slot: 10

	Method: UpdatePoser:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D9860
		Ram Offset 0x1850daa60
		Virtual Method Slot: 9

	Method: StoreDefaultState:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D9680
		Ram Offset 0x1850da880
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D0230
		Ram Offset 0x1850d1430
		Virtual Method Slot: 65535
