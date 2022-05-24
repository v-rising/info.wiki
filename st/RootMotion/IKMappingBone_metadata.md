Type: RootMotion.FinalIK.IKMappingBone:
	Base Class: 
		RootMotion.FinalIK.IKMapping

	Interfaces:

	Field: bone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x10
		Has Default: False

	Field: maintainRotationWeight
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: boneMap
		Type: RootMotion.FinalIK.IKMapping/BoneMap
		Offset in Defining Type: 0x20
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039BC830
		Ram Offset 0x1839bd430
		Virtual Method Slot: 4

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolver
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BC9D0
		Ram Offset 0x1839bd5d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BC940
		Ram Offset 0x1839bd540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BC8F0
		Ram Offset 0x1839bd4f0
		Virtual Method Slot: 65535

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BC760
		Ram Offset 0x1839bd360
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BC790
		Ram Offset 0x1839bd390
		Virtual Method Slot: 5

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: ReadPose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BC8D0
		Ram Offset 0x1839bd4d0
		Virtual Method Slot: 65535

	Method: WritePose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BC910
		Ram Offset 0x1839bd510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solverWeight
			Type: System.Single
			Default Value: 