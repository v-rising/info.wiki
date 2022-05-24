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
		File Offset 0x04FEEC00
		Ram Offset 0x184fefe00
		Virtual Method Slot: 65535

	Method: DisableRagdoll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FEEAB0
		Ram Offset 0x184fefcb0
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FEF470
		Ram Offset 0x184ff0670
		Virtual Method Slot: 65535

	Method: DisableRagdollSmooth:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x04FEEA40
		Ram Offset 0x184fefc40
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEF9E0
		Ram Offset 0x184ff0be0
		Virtual Method Slot: 65535

	Method: FixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEECF0
		Ram Offset 0x184fefef0
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEED80
		Ram Offset 0x184feff80
		Virtual Method Slot: 65535

	Method: AfterLastIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEEA10
		Ram Offset 0x184fefc10
		Virtual Method Slot: 65535

	Method: AfterAnimation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEE940
		Ram Offset 0x184fefb40
		Virtual Method Slot: 65535

	Method: OnFinalPose:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEEFF0
		Ram Offset 0x184ff01f0
		Virtual Method Slot: 65535

	Method: RagdollEnabler:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEF0D0
		Ram Offset 0x184ff02d0
		Virtual Method Slot: 65535

	Method: get_isRagdoll:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04FEFFC0
		Ram Offset 0x184ff11c0
		Virtual Method Slot: 65535

	Method: RecordVelocities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEF410
		Ram Offset 0x184ff0610
		Virtual Method Slot: 65535

	Method: get_ikUsed:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04FEFE70
		Ram Offset 0x184ff1070
		Virtual Method Slot: 65535

	Method: StoreLocalState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEF980
		Ram Offset 0x184ff0b80
		Virtual Method Slot: 65535

	Method: FixTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEEC80
		Ram Offset 0x184fefe80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEEEC0
		Ram Offset 0x184ff00c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FEFD70
		Ram Offset 0x184ff0f70
		Virtual Method Slot: 65535
