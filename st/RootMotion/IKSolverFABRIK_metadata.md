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
		File Offset 0x037A5BB0
		Ram Offset 0x1837a67b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SolveBackward:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A5AE0
		Ram Offset 0x1837a66e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: GetIKPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x037A3C30
		Ram Offset 0x1837a4830
		Virtual Method Slot: 5

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037A4CA0
		Ram Offset 0x1837a58a0
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037A57D0
		Ram Offset 0x1837a63d0
		Virtual Method Slot: 11

	Method: get_boneLengthCanBeZero:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 13

	Method: SolveJoint:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037A5C60
		Ram Offset 0x1837a6860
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
		File Offset 0x037A5200
		Ram Offset 0x1837a5e00
		Virtual Method Slot: 65535

	Method: OnPostSolve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A50A0
		Ram Offset 0x1837a5ca0
		Virtual Method Slot: 65535

	Method: Solve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A5D80
		Ram Offset 0x1837a6980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: ForwardReach:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A3920
		Ram Offset 0x1837a4520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SolverMove:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A5FD0
		Ram Offset 0x1837a6bd0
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
		File Offset 0x037A6160
		Ram Offset 0x1837a6d60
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
		File Offset 0x037A60A0
		Ram Offset 0x1837a6ca0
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
		File Offset 0x037A5E30
		Ram Offset 0x1837a6a30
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
		File Offset 0x037A3FC0
		Ram Offset 0x1837a4bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetParentSolverPosition:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037A3E40
		Ram Offset 0x1837a4a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetLimitedRotation:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x037A3CE0
		Ram Offset 0x1837a48e0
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
		File Offset 0x037A4130
		Ram Offset 0x1837a4d30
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
		File Offset 0x037A38E0
		Ram Offset 0x1837a44e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: BackwardReachUnlimited:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A36E0
		Ram Offset 0x1837a42e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: BackwardReachLimited:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A2F00
		Ram Offset 0x1837a3b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: MapToSolverPositions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A4AD0
		Ram Offset 0x1837a56d0
		Virtual Method Slot: 65535

	Method: MapToSolverPositionsLimited:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A49C0
		Ram Offset 0x1837a55c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A6240
		Ram Offset 0x1837a6e40
		Virtual Method Slot: 65535
