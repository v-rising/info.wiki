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
		File Offset 0x05177870
		Ram Offset 0x185178a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05177840
		Ram Offset 0x185178a40
		Virtual Method Slot: 65535

	Method: Stage1:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05177950
		Ram Offset 0x185178b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FABRIKChain[]
			Default Value: 
	Method: Stage2:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05177AA0
		Ram Offset 0x185178ca0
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
		File Offset 0x05177550
		Ram Offset 0x185178750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FABRIKChain[]
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05177C30
		Ram Offset 0x185178e30
		Virtual Method Slot: 65535
