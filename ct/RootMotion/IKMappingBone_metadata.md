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
		File Offset 0x050DFF90
		Ram Offset 0x1850e1190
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
		File Offset 0x050E0130
		Ram Offset 0x1850e1330
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E00A0
		Ram Offset 0x1850e12a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0050
		Ram Offset 0x1850e1250
		Virtual Method Slot: 65535

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050DFEC0
		Ram Offset 0x1850e10c0
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050DFEF0
		Ram Offset 0x1850e10f0
		Virtual Method Slot: 5

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: ReadPose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0030
		Ram Offset 0x1850e1230
		Virtual Method Slot: 65535

	Method: WritePose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050E0070
		Ram Offset 0x1850e1270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solverWeight
			Type: System.Single
			Default Value: 