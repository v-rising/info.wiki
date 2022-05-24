Type: RootMotion.FinalIK.BipedIK:
	Base Class: 
		RootMotion.SolverManager

	Interfaces:

	Field: references
		Type: RootMotion.BipedReferences
		Offset in Defining Type: 0x38
		Has Default: False

	Field: solvers
		Type: RootMotion.FinalIK.BipedIKSolvers
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0516BE60
		Ram Offset 0x18516d060
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0516BE20
		Ram Offset 0x18516d020
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0516C370
		Ram Offset 0x18516d570
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0516B6D0
		Ram Offset 0x18516c8d0
		Virtual Method Slot: 65535

	Method: GetIKPositionWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0516B850
		Ram Offset 0x18516ca50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: GetIKRotationWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0516B960
		Ram Offset 0x18516cb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: SetIKPositionWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516BEA0
		Ram Offset 0x18516d0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: SetIKRotationWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516BF90
		Ram Offset 0x18516d190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: SetIKPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516BF10
		Ram Offset 0x18516d110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
		Parameter 1:
			Name: IKPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SetIKRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516C000
		Ram Offset 0x18516d200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
		Parameter 1:
			Name: IKRotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: GetIKPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x0516B8C0
		Ram Offset 0x18516cac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: GetIKRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x0516B9D0
		Ram Offset 0x18516cbd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: SetLookAtWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516C0A0
		Ram Offset 0x18516d2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: bodyWeight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: headWeight
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: eyesWeight
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: clampWeight
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: clampWeightHead
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: clampWeightEyes
			Type: System.Single
			Default Value: 
	Method: SetLookAtPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516C070
		Ram Offset 0x18516d270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lookAtPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SetSpinePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516C0E0
		Ram Offset 0x18516d2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spinePosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SetSpineWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516C110
		Ram Offset 0x18516d310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: GetGoalIK:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolverLimb
		File Offset 0x0516B7E0
		Ram Offset 0x18516c9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: InitiateBipedIK:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E44B60
		Ram Offset 0x180e45d60
		Virtual Method Slot: 65535

	Method: UpdateBipedIK:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D541A0
		Ram Offset 0x180d553a0
		Virtual Method Slot: 65535

	Method: SetToDefaults:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516C140
		Ram Offset 0x18516d340
		Virtual Method Slot: 65535

	Method: FixTransforms:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0516B710
		Ram Offset 0x18516c910
		Virtual Method Slot: 6

	Method: InitiateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0516BA40
		Ram Offset 0x18516cc40
		Virtual Method Slot: 4

	Method: UpdateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0516C3B0
		Ram Offset 0x18516d5b0
		Virtual Method Slot: 5

	Method: LogWarning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF5040
		Ram Offset 0x184ff6240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0516C5E0
		Ram Offset 0x18516d7e0
		Virtual Method Slot: 65535
