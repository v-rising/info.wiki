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
		File Offset 0x04F704C0
		Ram Offset 0x184f716c0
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
		File Offset 0x04F70730
		Ram Offset 0x184f71930
		Virtual Method Slot: 65535

	Method: SetIKRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F70A10
		Ram Offset 0x184f71c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: SetIKRotationWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F709E0
		Ram Offset 0x184f71be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: GetIKRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x04F6ED10
		Ram Offset 0x184f6ff10
		Virtual Method Slot: 65535

	Method: GetIKRotationWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0E370
		Ram Offset 0x182b0f570
		Virtual Method Slot: 65535

	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x04F6EE80
		Ram Offset 0x184f70080
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x04F6ED20
		Ram Offset 0x184f6ff20
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F711D0
		Ram Offset 0x184f723d0
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F6E800
		Ram Offset 0x184f6fa00
		Virtual Method Slot: 8

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F6F420
		Ram Offset 0x184f70620
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: SetChain:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F70950
		Ram Offset 0x184f71b50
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
		File Offset 0x04F70A20
		Ram Offset 0x184f71c20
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
		File Offset 0x04F6EB50
		Ram Offset 0x184f6fd50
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
		File Offset 0x04F6F8E0
		Ram Offset 0x184f70ae0
		Virtual Method Slot: 10

	Method: IsDirectHierarchy:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04F6F2F0
		Ram Offset 0x184f704f0
		Virtual Method Slot: 65535

	Method: InitiateBones:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F6F000
		Ram Offset 0x184f70200
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F6FAF0
		Ram Offset 0x184f70cf0
		Virtual Method Slot: 11

	Method: OnInitiateVirtual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 12

	Method: OnUpdateVirtual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: OnPostSolveVirtual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 14

	Method: GetBendDirection:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x04F6E860
		Ram Offset 0x184f6fa60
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
		File Offset 0x04F71220
		Ram Offset 0x184f72420
		Virtual Method Slot: 65535
