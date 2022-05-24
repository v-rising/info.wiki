Type: RootMotion.FinalIK.InteractionLookAt:
	Base Class: 
		System.Object

	Interfaces:

	Field: ik
		Type: RootMotion.FinalIK.LookAtIK
		Offset in Defining Type: 0x10
		Has Default: False

	Field: lerpSpeed
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: weightSpeed
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: isPaused
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: lookAtTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: stopLookTime
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: firstFBBIKSolve
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Look:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE2940
		Ram Offset 0x184fe3b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: time
			Type: System.Single
			Default Value: 
	Method: OnFixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE2AF0
		Ram Offset 0x184fe3cf0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE2DA0
		Ram Offset 0x184fe3fa0
		Virtual Method Slot: 65535

	Method: SolveSpine:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE2C70
		Ram Offset 0x184fe3e70
		Virtual Method Slot: 65535

	Method: SolveHead:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE2B90
		Ram Offset 0x184fe3d90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FE3040
		Ram Offset 0x184fe4240
		Virtual Method Slot: 65535
