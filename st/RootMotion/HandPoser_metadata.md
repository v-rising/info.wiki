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
		File Offset 0x039B5CA0
		Ram Offset 0x1839b68a0
		Virtual Method Slot: 7

	Method: InitiatePoser:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B5EC0
		Ram Offset 0x1839b6ac0
		Virtual Method Slot: 8

	Method: FixPoserTransforms:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B5D70
		Ram Offset 0x1839b6970
		Virtual Method Slot: 10

	Method: UpdatePoser:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B6100
		Ram Offset 0x1839b6d00
		Virtual Method Slot: 9

	Method: StoreDefaultState:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B5F20
		Ram Offset 0x1839b6b20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039ACAD0
		Ram Offset 0x1839ad6d0
		Virtual Method Slot: 65535
