Type: RootMotion.FinalIK.IKMapping:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.IKMapping/BoneMap

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 4

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolver
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: BoneIsValid:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x050E3220
		Ram Offset 0x1850e4420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: solver
			Type: RootMotion.FinalIK.IKSolver
			Default Value: 
		Parameter 2:
			Name: message
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: logger
			Type: RootMotion.Warning/Logger
			Default Value: 
	Method: SolveFABRIKJoint:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x050E3360
		Ram Offset 0x1850e4560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos1
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: pos2
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
