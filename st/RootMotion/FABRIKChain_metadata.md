Type: RootMotion.FinalIK.FABRIKChain:
	Base Class: 
		System.Object

	Interfaces:

	Field: ik
		Type: RootMotion.FinalIK.FABRIK
		Offset in Defining Type: 0x10
		Has Default: False

	Field: pull
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: pin
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: children
		Type: System.Int32[]
		Offset in Defining Type: 0x20
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03A4A7B0
		Ram Offset 0x183a4b3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A4A780
		Ram Offset 0x183a4b380
		Virtual Method Slot: 65535

	Method: Stage1:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A4A890
		Ram Offset 0x183a4b490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FABRIKChain[]
			Default Value: 
	Method: Stage2:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A4A9E0
		Ram Offset 0x183a4b5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rootPosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: chain
			Type: RootMotion.FinalIK.FABRIKChain[]
			Default Value: 
	Method: GetCentroid:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x03A4A490
		Ram Offset 0x183a4b090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FABRIKChain[]
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A4AB70
		Ram Offset 0x183a4b770
		Virtual Method Slot: 65535
