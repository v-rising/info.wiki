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
		File Offset 0x03A3EDA0
		Ram Offset 0x183a3f9a0
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A3ED60
		Ram Offset 0x183a3f960
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A3F2B0
		Ram Offset 0x183a3feb0
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A3E610
		Ram Offset 0x183a3f210
		Virtual Method Slot: 65535

	Method: GetIKPositionWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03A3E790
		Ram Offset 0x183a3f390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: GetIKRotationWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03A3E8A0
		Ram Offset 0x183a3f4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: SetIKPositionWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3EDE0
		Ram Offset 0x183a3f9e0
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
		File Offset 0x03A3EED0
		Ram Offset 0x183a3fad0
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
		File Offset 0x03A3EE50
		Ram Offset 0x183a3fa50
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
		File Offset 0x03A3EF40
		Ram Offset 0x183a3fb40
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
		File Offset 0x03A3E800
		Ram Offset 0x183a3f400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: GetIKRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x03A3E910
		Ram Offset 0x183a3f510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: SetLookAtWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3EFE0
		Ram Offset 0x183a3fbe0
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
		File Offset 0x03A3EFB0
		Ram Offset 0x183a3fbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lookAtPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SetSpinePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3F020
		Ram Offset 0x183a3fc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spinePosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SetSpineWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3F050
		Ram Offset 0x183a3fc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: GetGoalIK:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolverLimb
		File Offset 0x03A3E720
		Ram Offset 0x183a3f320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: InitiateBipedIK:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F82440
		Ram Offset 0x180f83040
		Virtual Method Slot: 65535

	Method: UpdateBipedIK:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0218F8E0
		Ram Offset 0x1821904e0
		Virtual Method Slot: 65535

	Method: SetToDefaults:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3F080
		Ram Offset 0x183a3fc80
		Virtual Method Slot: 65535

	Method: FixTransforms:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03A3E650
		Ram Offset 0x183a3f250
		Virtual Method Slot: 6

	Method: InitiateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03A3E980
		Ram Offset 0x183a3f580
		Virtual Method Slot: 4

	Method: UpdateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03A3F2F0
		Ram Offset 0x183a3fef0
		Virtual Method Slot: 5

	Method: LogWarning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387F350
		Ram Offset 0x18387ff50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03A3F520
		Ram Offset 0x183a40120
		Virtual Method Slot: 65535
