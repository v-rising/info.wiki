Type: RootMotion.FinalIK.BipedIKSolvers:
	Base Class: 
		System.Object

	Interfaces:

	Field: leftFoot
		Type: RootMotion.FinalIK.IKSolverLimb
		Offset in Defining Type: 0x10
		Has Default: False

	Field: rightFoot
		Type: RootMotion.FinalIK.IKSolverLimb
		Offset in Defining Type: 0x18
		Has Default: False

	Field: leftHand
		Type: RootMotion.FinalIK.IKSolverLimb
		Offset in Defining Type: 0x20
		Has Default: False

	Field: rightHand
		Type: RootMotion.FinalIK.IKSolverLimb
		Offset in Defining Type: 0x28
		Has Default: False

	Field: spine
		Type: RootMotion.FinalIK.IKSolverFABRIK
		Offset in Defining Type: 0x30
		Has Default: False

	Field: lookAt
		Type: RootMotion.FinalIK.IKSolverLookAt
		Offset in Defining Type: 0x38
		Has Default: False

	Field: aim
		Type: RootMotion.FinalIK.IKSolverAim
		Offset in Defining Type: 0x40
		Has Default: False

	Field: pelvis
		Type: RootMotion.FinalIK.Constraints
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _limbs
		Type: RootMotion.FinalIK.IKSolverLimb[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ikSolvers
		Type: RootMotion.FinalIK.IKSolver[]
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_limbs:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolverLimb[]
		File Offset 0x0516B4D0
		Ram Offset 0x18516c6d0
		Virtual Method Slot: 65535

	Method: get_ikSolvers:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver[]
		File Offset 0x0516B1C0
		Ram Offset 0x18516c3c0
		Virtual Method Slot: 65535

	Method: AssignReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516AE60
		Ram Offset 0x18516c060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516B000
		Ram Offset 0x18516c200
		Virtual Method Slot: 65535
