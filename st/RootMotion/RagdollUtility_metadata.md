Type: RootMotion.FinalIK.RagdollUtility:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.RagdollUtility/Rigidbone
		RootMotion.FinalIK.RagdollUtility/Child
		RootMotion.FinalIK.RagdollUtility/<DisableRagdollSmooth>d__21

	Field: ik
		Type: RootMotion.FinalIK.IK
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ragdollToAnimationTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: applyIkOnRagdoll
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: applyVelocity
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: applyAngularVelocity
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: animator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0x30
		Has Default: False

	Field: rigidbones
		Type: RootMotion.FinalIK.RagdollUtility/Rigidbone[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: children
		Type: RootMotion.FinalIK.RagdollUtility/Child[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: enableRagdollFlag
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: animatorUpdateMode
		Type: UnityEngine.AnimatorUpdateMode
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: allIKComponents
		Type: RootMotion.FinalIK.IK[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: fixTransforms
		Type: System.Boolean[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ragdollWeight
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ragdollWeightV
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: fixedFrame
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: disabledIKComponents
		Type: System.Boolean[]
		Offset in Defining Type: 0x70
		Has Default: False

	Method: EnableRagdoll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03878F10
		Ram Offset 0x183879b10
		Virtual Method Slot: 65535

	Method: DisableRagdoll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03878DC0
		Ram Offset 0x1838799c0
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03879780
		Ram Offset 0x18387a380
		Virtual Method Slot: 65535

	Method: DisableRagdollSmooth:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x03878D50
		Ram Offset 0x183879950
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03879CF0
		Ram Offset 0x18387a8f0
		Virtual Method Slot: 65535

	Method: FixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03879000
		Ram Offset 0x183879c00
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03879090
		Ram Offset 0x183879c90
		Virtual Method Slot: 65535

	Method: AfterLastIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03878D20
		Ram Offset 0x183879920
		Virtual Method Slot: 65535

	Method: AfterAnimation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03878C50
		Ram Offset 0x183879850
		Virtual Method Slot: 65535

	Method: OnFinalPose:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03879300
		Ram Offset 0x183879f00
		Virtual Method Slot: 65535

	Method: RagdollEnabler:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x038793E0
		Ram Offset 0x183879fe0
		Virtual Method Slot: 65535

	Method: get_isRagdoll:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0387A2D0
		Ram Offset 0x18387aed0
		Virtual Method Slot: 65535

	Method: RecordVelocities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03879720
		Ram Offset 0x18387a320
		Virtual Method Slot: 65535

	Method: get_ikUsed:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0387A180
		Ram Offset 0x18387ad80
		Virtual Method Slot: 65535

	Method: StoreLocalState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03879C90
		Ram Offset 0x18387a890
		Virtual Method Slot: 65535

	Method: FixTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03878F90
		Ram Offset 0x183879b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x038791D0
		Ram Offset 0x183879dd0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387A080
		Ram Offset 0x18387ac80
		Virtual Method Slot: 65535
