Type: RootMotion.FinalIK.IKSolverFABRIK:
	Base Class: 
		RootMotion.FinalIK.IKSolverHeuristic

	Interfaces:

	Field: OnPreIteration
		Type: RootMotion.FinalIK.IKSolver/IterationDelegate
		Offset in Defining Type: 0x88
		Has Default: False

	Field: limitedBones
		Type: System.Boolean[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: solverLocalPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x98
		Has Default: False

	Method: SolveForward:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F60960
		Ram Offset 0x184f61b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SolveBackward:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F60890
		Ram Offset 0x184f61a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: GetIKPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x04F5E9E0
		Ram Offset 0x184f5fbe0
		Virtual Method Slot: 5

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F5FA50
		Ram Offset 0x184f60c50
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F60580
		Ram Offset 0x184f61780
		Virtual Method Slot: 11

	Method: get_boneLengthCanBeZero:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 13

	Method: SolveJoint:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04F60A10
		Ram Offset 0x184f61c10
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
	Method: OnPreSolve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5FFB0
		Ram Offset 0x184f611b0
		Virtual Method Slot: 65535

	Method: OnPostSolve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5FE50
		Ram Offset 0x184f61050
		Virtual Method Slot: 65535

	Method: Solve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F60B30
		Ram Offset 0x184f61d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: ForwardReach:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5E6D0
		Ram Offset 0x184f5f8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SolverMove:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F60D80
		Ram Offset 0x184f61f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: offset
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SolverRotate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F60F10
		Ram Offset 0x184f62110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: recursive
			Type: System.Boolean
			Default Value: 
	Method: SolverRotateChildren:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F60E50
		Ram Offset 0x184f62050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: SolverMoveChildrenAroundPoint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F60BE0
		Ram Offset 0x184f61de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: GetParentSolverRotation:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x04F5ED70
		Ram Offset 0x184f5ff70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetParentSolverPosition:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04F5EBF0
		Ram Offset 0x184f5fdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetLimitedRotation:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x04F5EA90
		Ram Offset 0x184f5fc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: q
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 2:
			Name: changed
			Type: System.Boolean
			Default Value: 
	Method: LimitForward:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5EEE0
		Ram Offset 0x184f600e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotateBone
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: limitBone
			Type: System.Int32
			Default Value: 
	Method: BackwardReach:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5E690
		Ram Offset 0x184f5f890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: BackwardReachUnlimited:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5E490
		Ram Offset 0x184f5f690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: BackwardReachLimited:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5DCB0
		Ram Offset 0x184f5eeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: MapToSolverPositions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5F880
		Ram Offset 0x184f60a80
		Virtual Method Slot: 65535

	Method: MapToSolverPositionsLimited:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5F770
		Ram Offset 0x184f60970
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F60FF0
		Ram Offset 0x184f621f0
		Virtual Method Slot: 65535
