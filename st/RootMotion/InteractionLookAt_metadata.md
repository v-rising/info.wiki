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
		File Offset 0x0386CC40
		Ram Offset 0x18386d840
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
		File Offset 0x0386CDF0
		Ram Offset 0x18386d9f0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D0A0
		Ram Offset 0x18386dca0
		Virtual Method Slot: 65535

	Method: SolveSpine:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386CF70
		Ram Offset 0x18386db70
		Virtual Method Slot: 65535

	Method: SolveHead:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386CE90
		Ram Offset 0x18386da90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386D340
		Ram Offset 0x18386df40
		Virtual Method Slot: 65535
