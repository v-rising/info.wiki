Type: RootMotion.FinalIK.IKSolverTrigonometric:
	Base Class: 
		RootMotion.FinalIK.IKSolver

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone

	Field: target
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x58
		Has Default: False

	Field: IKRotationWeight
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: IKRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x64
		Has Default: False

	Field: bendNormal
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x74
		Has Default: False

	Field: bone1
		Type: RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone
		Offset in Defining Type: 0x80
		Has Default: False

	Field: bone2
		Type: RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone
		Offset in Defining Type: 0x88
		Has Default: False

	Field: bone3
		Type: RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone
		Offset in Defining Type: 0x90
		Has Default: False

	Field: weightIKPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x98
		Has Default: False

	Field: directHierarchy
		Type: System.Boolean
		Offset in Defining Type: 0xA4
		Has Default: False

	Method: SetBendGoalPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B5710
		Ram Offset 0x1837b6310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goalPosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: SetBendPlaneToCurrent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B5980
		Ram Offset 0x1837b6580
		Virtual Method Slot: 65535

	Method: SetIKRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B5C60
		Ram Offset 0x1837b6860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: SetIKRotationWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B5C30
		Ram Offset 0x1837b6830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: GetIKRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x037B3F60
		Ram Offset 0x1837b4b60
		Virtual Method Slot: 65535

	Method: GetIKRotationWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DD2C0
		Ram Offset 0x1811ddec0
		Virtual Method Slot: 65535

	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x037B40D0
		Ram Offset 0x1837b4cd0
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x037B3F70
		Ram Offset 0x1837b4b70
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B6420
		Ram Offset 0x1837b7020
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B3A50
		Ram Offset 0x1837b4650
		Virtual Method Slot: 8

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037B4670
		Ram Offset 0x1837b5270
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: SetChain:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037B5BA0
		Ram Offset 0x1837b67a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone1
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: bone2
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: bone3
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: Solve:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B5C70
		Ram Offset 0x1837b6870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone1
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: bone2
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: bone3
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: targetPosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 4:
			Name: bendNormal
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 5:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: GetDirectionToBendPoint:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037B3DA0
		Ram Offset 0x1837b49a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: directionMag
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: bendDirection
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: sqrMag1
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: sqrMag2
			Type: System.Single
			Default Value: 
	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B4B30
		Ram Offset 0x1837b5730
		Virtual Method Slot: 10

	Method: IsDirectHierarchy:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x037B4540
		Ram Offset 0x1837b5140
		Virtual Method Slot: 65535

	Method: InitiateBones:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037B4250
		Ram Offset 0x1837b4e50
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037B4D40
		Ram Offset 0x1837b5940
		Virtual Method Slot: 11

	Method: OnInitiateVirtual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 12

	Method: OnUpdateVirtual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: OnPostSolveVirtual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 14

	Method: GetBendDirection:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x037B3AB0
		Ram Offset 0x1837b46b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: IKPosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: bendNormal
			Type: UnityEngine.Vector3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037B6470
		Ram Offset 0x1837b7070
		Virtual Method Slot: 65535
