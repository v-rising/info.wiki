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
		File Offset 0x04F58600
		Ram Offset 0x184f59800
		Virtual Method Slot: 65535

	Method: get_transformAxis:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x04F59FF0
		Ram Offset 0x184f5b1f0
		Virtual Method Slot: 65535

	Method: get_transformPoleAxis:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x04F5A080
		Ram Offset 0x184f5b280
		Virtual Method Slot: 65535

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F58C40
		Ram Offset 0x184f59e40
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F58FF0
		Ram Offset 0x184f5a1f0
		Virtual Method Slot: 11

	Method: get_minBones:
		Accessibility: Family
		Return Type: System.Int32
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 12

	Method: Solve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F59D20
		Ram Offset 0x184f5af20
		Virtual Method Slot: 65535

	Method: GetClampedIKPosition:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04F58720
		Ram Offset 0x184f59920
		Virtual Method Slot: 65535

	Method: RotateToTarget:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F596E0
		Ram Offset 0x184f5a8e0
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
		File Offset 0x04F59F20
		Ram Offset 0x184f5b120
		Virtual Method Slot: 15

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F59E60
		Ram Offset 0x184f5b060
		Virtual Method Slot: 65535
