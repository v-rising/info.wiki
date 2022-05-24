Type: RootMotion.FinalIK.IKSolverAim:
	Base Class: 
		RootMotion.FinalIK.IKSolverHeuristic

	Interfaces:

	Field: transform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x88
		Has Default: False

	Field: axis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x90
		Has Default: False

	Field: poleAxis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: polePosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: poleWeight
		Type: System.Single
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: poleTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: clampWeight
		Type: System.Single
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: clampSmoothing
		Type: System.Int32
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: OnPreIteration
		Type: RootMotion.FinalIK.IKSolver/IterationDelegate
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: step
		Type: System.Single
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: clampedIKPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: transformLimit
		Type: RootMotion.FinalIK.RotationLimit
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: lastTransform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: GetAngle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0379D850
		Ram Offset 0x18379e450
		Virtual Method Slot: 65535

	Method: get_transformAxis:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x0379F240
		Ram Offset 0x18379fe40
		Virtual Method Slot: 65535

	Method: get_transformPoleAxis:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x0379F2D0
		Ram Offset 0x18379fed0
		Virtual Method Slot: 65535

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0379DE90
		Ram Offset 0x18379ea90
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0379E240
		Ram Offset 0x18379ee40
		Virtual Method Slot: 11

	Method: get_minBones:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 12

	Method: Solve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0379EF70
		Ram Offset 0x18379fb70
		Virtual Method Slot: 65535

	Method: GetClampedIKPosition:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x0379D970
		Ram Offset 0x18379e570
		Virtual Method Slot: 65535

	Method: RotateToTarget:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0379E930
		Ram Offset 0x18379f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetPosition
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: bone
			Type: RootMotion.FinalIK.IKSolver/Bone
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: get_localDirection:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x0379F170
		Ram Offset 0x18379fd70
		Virtual Method Slot: 15

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0379F0B0
		Ram Offset 0x18379fcb0
		Virtual Method Slot: 65535
