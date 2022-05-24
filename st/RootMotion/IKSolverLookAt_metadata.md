Type: RootMotion.FinalIK.IKSolverLookAt:
	Base Class: 
		RootMotion.FinalIK.IKSolver

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone

	Field: target
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x58
		Has Default: False

	Field: spine
		Type: RootMotion.FinalIK.IKSolverLookAt/LookAtBone[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: head
		Type: RootMotion.FinalIK.IKSolverLookAt/LookAtBone
		Offset in Defining Type: 0x68
		Has Default: False

	Field: eyes
		Type: RootMotion.FinalIK.IKSolverLookAt/LookAtBone[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: bodyWeight
		Type: System.Single
		Offset in Defining Type: 0x78
		Has Default: False

	Field: headWeight
		Type: System.Single
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: eyesWeight
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: clampWeight
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Field: clampWeightHead
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: clampWeightEyes
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: clampSmoothing
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Field: spineWeightCurve
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x98
		Has Default: False

	Field: spineTargetOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: spineForwards
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: headForwards
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: eyeForward
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: SetLookAtWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B2650
		Ram Offset 0x1837b3250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: SetLookAtWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B2470
		Ram Offset 0x1837b3070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: bodyWeight
			Type: System.Single
			Default Value: 
	Method: SetLookAtWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B2680
		Ram Offset 0x1837b3280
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
	Method: SetLookAtWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B24D0
		Ram Offset 0x1837b30d0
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
	Method: SetLookAtWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B2570
		Ram Offset 0x1837b3170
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
	Method: SetLookAtWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B2700
		Ram Offset 0x1837b3300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: bodyWeight
			Type: System.Single
			Default Value: 0
		Parameter 2:
			Name: headWeight
			Type: System.Single
			Default Value: 1
		Parameter 3:
			Name: eyesWeight
			Type: System.Single
			Default Value: 0.5
		Parameter 4:
			Name: clampWeight
			Type: System.Single
			Default Value: 0.5
		Parameter 5:
			Name: clampWeightHead
			Type: System.Single
			Default Value: 0.5
		Parameter 6:
			Name: clampWeightEyes
			Type: System.Single
			Default Value: 0.3
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B33B0
		Ram Offset 0x1837b3fb0
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B1020
		Ram Offset 0x1837b1c20
		Virtual Method Slot: 8

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037B1A00
		Ram Offset 0x1837b2600
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x037B16E0
		Ram Offset 0x1837b22e0
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x037B1520
		Ram Offset 0x1837b2120
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: SetChain:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037B23B0
		Ram Offset 0x1837b2fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spine
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: head
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: eyes
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 3:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B1D30
		Ram Offset 0x1837b2930
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B2110
		Ram Offset 0x1837b2d10
		Virtual Method Slot: 11

	Method: get_spineIsValid:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x037B3960
		Ram Offset 0x1837b4560
		Virtual Method Slot: 65535

	Method: get_spineIsEmpty:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x037B3940
		Ram Offset 0x1837b4540
		Virtual Method Slot: 65535

	Method: SolveSpine:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B30D0
		Ram Offset 0x1837b3cd0
		Virtual Method Slot: 65535

	Method: get_headIsValid:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x037B3930
		Ram Offset 0x1837b4530
		Virtual Method Slot: 65535

	Method: get_headIsEmpty:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x037B38C0
		Ram Offset 0x1837b44c0
		Virtual Method Slot: 65535

	Method: SolveHead:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B2DA0
		Ram Offset 0x1837b39a0
		Virtual Method Slot: 65535

	Method: get_eyesIsValid:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x037B37D0
		Ram Offset 0x1837b43d0
		Virtual Method Slot: 65535

	Method: get_eyesIsEmpty:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x037B37B0
		Ram Offset 0x1837b43b0
		Virtual Method Slot: 65535

	Method: SolveEyes:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B2810
		Ram Offset 0x1837b3410
		Virtual Method Slot: 65535

	Method: GetForwards:
		Accessibility: Family
		Return Type: UnityEngine.Vector3[]
		File Offset 0x037B11A0
		Ram Offset 0x1837b1da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forwards
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 1:
			Name: baseForward
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: targetForward
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: bones
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: clamp
			Type: System.Single
			Default Value: 
	Method: SetBones:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B21F0
		Ram Offset 0x1837b2df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: bones
			Type: RootMotion.FinalIK.IKSolverLookAt/LookAtBone[]
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B3510
		Ram Offset 0x1837b4110
		Virtual Method Slot: 65535
