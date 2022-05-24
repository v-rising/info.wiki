Type: RootMotion.FinalIK.IKSolverHeuristic:
	Base Class: 
		RootMotion.FinalIK.IKSolver

	Interfaces:

	Field: target
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x58
		Has Default: False

	Field: tolerance
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: maxIterations
		Type: System.Int32
		Offset in Defining Type: 0x64
		Has Default: False

	Field: useRotationLimits
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: XY
		Type: System.Boolean
		Offset in Defining Type: 0x69
		Has Default: False

	Field: bones
		Type: RootMotion.FinalIK.IKSolver/Bone[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: lastLocalDirection
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x78
		Has Default: False

	Field: chainLength
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Method: SetChain:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F68A50
		Ram Offset 0x184f69c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hierarchy
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: AddBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F67760
		Ram Offset 0x184f68960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F68F00
		Ram Offset 0x184f6a100
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F67930
		Ram Offset 0x184f68b30
		Virtual Method Slot: 8

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F68600
		Ram Offset 0x184f69800
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x04F679C0
		Ram Offset 0x184f68bc0
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_minBones:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 12

	Method: get_boneLengthCanBeZero:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 13

	Method: get_allowCommonParent:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 14

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 11

	Method: InitiateBones:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F67F30
		Ram Offset 0x184f69130
		Virtual Method Slot: 65535

	Method: get_localDirection:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x04F68F80
		Ram Offset 0x184f6a180
		Virtual Method Slot: 15

	Method: get_positionOffset:
		Accessibility: Family
		Return Type: System.Single
		File Offset 0x04F69120
		Ram Offset 0x184f6a320
		Virtual Method Slot: 65535

	Method: GetSingularityOffset:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x04F67AE0
		Ram Offset 0x184f68ce0
		Virtual Method Slot: 65535

	Method: SingularityDetected:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04F68C10
		Ram Offset 0x184f69e10
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F5C3B0
		Ram Offset 0x184f5d5b0
		Virtual Method Slot: 65535
