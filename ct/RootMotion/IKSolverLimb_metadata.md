Type: RootMotion.FinalIK.IKSolverLimb:
	Base Class: 
		RootMotion.FinalIK.IKSolverTrigonometric

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.IKSolverLimb/BendModifier
		RootMotion.FinalIK.IKSolverLimb/AxisDirection

	Field: goal
		Type: UnityEngine.AvatarIKGoal
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: bendModifier
		Type: RootMotion.FinalIK.IKSolverLimb/BendModifier
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: maintainRotationWeight
		Type: System.Single
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: bendModifierWeight
		Type: System.Single
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: bendGoal
		Type: UnityEngine.Transform
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: maintainBendFor1Frame
		Type: System.Boolean
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: maintainRotationFor1Frame
		Type: System.Boolean
		Offset in Defining Type: 0xC1
		Has Default: False

	Field: defaultRootRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: parentDefaultRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: bone3RotationBeforeSolve
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: maintainRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xF4
		Has Default: False

	Field: bone3DefaultRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x104
		Has Default: False

	Field: _bendNormal
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x114
		Has Default: False

	Field: animationNormal
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x120
		Has Default: False

	Field: axisDirectionsLeft
		Type: RootMotion.FinalIK.IKSolverLimb/AxisDirection[]
		Offset in Defining Type: 0x130
		Has Default: False

	Field: axisDirectionsRight
		Type: RootMotion.FinalIK.IKSolverLimb/AxisDirection[]
		Offset in Defining Type: 0x138
		Has Default: False

	Method: MaintainRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F6B340
		Ram Offset 0x184f6c540
		Virtual Method Slot: 65535

	Method: MaintainBend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F6B2F0
		Ram Offset 0x184f6c4f0
		Virtual Method Slot: 65535

	Method: OnInitiateVirtual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F6B390
		Ram Offset 0x184f6c590
		Virtual Method Slot: 12

	Method: OnUpdateVirtual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F6B870
		Ram Offset 0x184f6ca70
		Virtual Method Slot: 13

	Method: OnPostSolveVirtual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F6B7A0
		Ram Offset 0x184f6c9a0
		Virtual Method Slot: 14

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F6BC80
		Ram Offset 0x184f6ce80
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F6BD10
		Ram Offset 0x184f6cf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goal
			Type: UnityEngine.AvatarIKGoal
			Default Value: 
	Method: get_axisDirections:
		Accessibility: Private
		Return Type: RootMotion.FinalIK.IKSolverLimb/AxisDirection[]
		File Offset 0x04F6BDB0
		Ram Offset 0x184f6cfb0
		Virtual Method Slot: 65535

	Method: StoreAxisDirections:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F6B980
		Ram Offset 0x184f6cb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: axisDirections
			Type: RootMotion.FinalIK.IKSolverLimb/AxisDirection[]
			Default Value: 
	Method: GetModifiedBendNormal:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04F6A5E0
		Ram Offset 0x184f6b7e0
		Virtual Method Slot: 65535
