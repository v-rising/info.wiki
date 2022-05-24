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
		File Offset 0x04F6D400
		Ram Offset 0x184f6e600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: SetLookAtWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F6D220
		Ram Offset 0x184f6e420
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
		File Offset 0x04F6D430
		Ram Offset 0x184f6e630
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
		File Offset 0x04F6D280
		Ram Offset 0x184f6e480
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
		File Offset 0x04F6D320
		Ram Offset 0x184f6e520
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
		File Offset 0x04F6D4B0
		Ram Offset 0x184f6e6b0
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
		File Offset 0x04F6E160
		Ram Offset 0x184f6f360
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F6BDD0
		Ram Offset 0x184f6cfd0
		Virtual Method Slot: 8

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F6C7B0
		Ram Offset 0x184f6d9b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x04F6C490
		Ram Offset 0x184f6d690
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x04F6C2D0
		Ram Offset 0x184f6d4d0
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: SetChain:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F6D160
		Ram Offset 0x184f6e360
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
		File Offset 0x04F6CAE0
		Ram Offset 0x184f6dce0
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F6CEC0
		Ram Offset 0x184f6e0c0
		Virtual Method Slot: 11

	Method: get_spineIsValid:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04F6E710
		Ram Offset 0x184f6f910
		Virtual Method Slot: 65535

	Method: get_spineIsEmpty:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04F6E6F0
		Ram Offset 0x184f6f8f0
		Virtual Method Slot: 65535

	Method: SolveSpine:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F6DE80
		Ram Offset 0x184f6f080
		Virtual Method Slot: 65535

	Method: get_headIsValid:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04F6E6E0
		Ram Offset 0x184f6f8e0
		Virtual Method Slot: 65535

	Method: get_headIsEmpty:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04F6E670
		Ram Offset 0x184f6f870
		Virtual Method Slot: 65535

	Method: SolveHead:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F6DB50
		Ram Offset 0x184f6ed50
		Virtual Method Slot: 65535

	Method: get_eyesIsValid:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04F6E580
		Ram Offset 0x184f6f780
		Virtual Method Slot: 65535

	Method: get_eyesIsEmpty:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x04F6E560
		Ram Offset 0x184f6f760
		Virtual Method Slot: 65535

	Method: SolveEyes:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F6D5C0
		Ram Offset 0x184f6e7c0
		Virtual Method Slot: 65535

	Method: GetForwards:
		Accessibility: Family
		Return Type: UnityEngine.Vector3[]
		File Offset 0x04F6BF50
		Ram Offset 0x184f6d150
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
		File Offset 0x04F6CFA0
		Ram Offset 0x184f6e1a0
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
		File Offset 0x04F6E2C0
		Ram Offset 0x184f6f4c0
		Virtual Method Slot: 65535
