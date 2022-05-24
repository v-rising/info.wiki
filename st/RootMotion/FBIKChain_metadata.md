Type: RootMotion.FinalIK.FBIKChain:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.FBIKChain/ChildConstraint
		RootMotion.FinalIK.FBIKChain/Smoothing

	Static Field: maxLimbLength
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.99999

	Field: pin
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: pull
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: push
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: pushParent
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: reach
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: reachSmoothing
		Type: RootMotion.FinalIK.FBIKChain/Smoothing
		Offset in Defining Type: 0x24
		Has Default: False

	Field: pushSmoothing
		Type: RootMotion.FinalIK.FBIKChain/Smoothing
		Offset in Defining Type: 0x28
		Has Default: False

	Field: nodes
		Type: RootMotion.FinalIK.IKSolver/Node[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: children
		Type: System.Int32[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: childConstraints
		Type: RootMotion.FinalIK.FBIKChain/ChildConstraint[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: bendConstraint
		Type: RootMotion.FinalIK.IKConstraintBend
		Offset in Defining Type: 0x48
		Has Default: False

	Field: rootLength
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: initiated
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: length
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: distance
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: reachForce
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: pullParentSum
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: crossFades
		Type: System.Single[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: sqrMag1
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: sqrMag2
		Type: System.Single
		Offset in Defining Type: 0x74
		Has Default: False

	Field: sqrMagDif
		Type: System.Single
		Offset in Defining Type: 0x78
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A530C0
		Ram Offset 0x183a53cc0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A52E40
		Ram Offset 0x183a53a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pin
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: pull
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: nodeTransforms
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: SetNodes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A51A30
		Ram Offset 0x183a52630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneTransforms
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: GetNodeIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03A506F0
		Ram Offset 0x183a512f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneTransform
			Type: UnityEngine.Transform
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03A509D0
		Ram Offset 0x183a515d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A507E0
		Ram Offset 0x183a513e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: ReadPose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A51370
		Ram Offset 0x183a51f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
		Parameter 1:
			Name: fullBody
			Type: System.Boolean
			Default Value: 
	Method: CalculateBoneLengths:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4FC00
		Ram Offset 0x183a50800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: Reach:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A50F60
		Ram Offset 0x183a51b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: Push:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03A50B00
		Ram Offset 0x183a51700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: SolveTrigonometric:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A52110
		Ram Offset 0x183a52d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
		Parameter 1:
			Name: calculateBendDirection
			Type: System.Boolean
			Default Value: False
	Method: Stage1:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A52620
		Ram Offset 0x183a53220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: Stage2:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A52CB0
		Ram Offset 0x183a538b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SolveConstraintSystems:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A51C20
		Ram Offset 0x183a52820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: SolveFABRIKJoint:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x039BFC00
		Ram Offset 0x1839c0800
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
	Method: GetDirToBendPoint:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x03A50530
		Ram Offset 0x183a51130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: bendDirection
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: directionMagnitude
			Type: System.Single
			Default Value: 
	Method: SolveChildConstraints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A51B90
		Ram Offset 0x183a52790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: SolveLinearConstraint:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A51F60
		Ram Offset 0x183a52b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node1
			Type: RootMotion.FinalIK.IKSolver/Node
			Default Value: 
		Parameter 1:
			Name: node2
			Type: RootMotion.FinalIK.IKSolver/Node
			Default Value: 
		Parameter 2:
			Name: crossFade
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: ForwardReach:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A50330
		Ram Offset 0x183a50f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: BackwardReach:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A4F900
		Ram Offset 0x183a50500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 