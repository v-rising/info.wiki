Type: RootMotion.FinalIK.IKConstraintBend:
	Base Class: 
		System.Object

	Interfaces:

	Field: bone1
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x10
		Has Default: False

	Field: bone2
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: bone3
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: bendGoal
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: direction
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x30
		Has Default: False

	Field: rotationOffset
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: defaultLocalDirection
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x50
		Has Default: False

	Field: defaultChildDirection
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: clampF
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: chainIndex1
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: nodeIndex1
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Field: chainIndex2
		Type: System.Int32
		Offset in Defining Type: 0x74
		Has Default: False

	Field: nodeIndex2
		Type: System.Int32
		Offset in Defining Type: 0x78
		Has Default: False

	Field: chainIndex3
		Type: System.Int32
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: nodeIndex3
		Type: System.Int32
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <initiated>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x84
		Has Default: False

	Field: limbOrientationsSet
		Type: System.Boolean
		Offset in Defining Type: 0x85
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039B9860
		Ram Offset 0x1839ba460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
		Parameter 1:
			Name: logger
			Type: RootMotion.Warning/Logger
			Default Value: 
	Method: get_initiated:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x020A5D50
		Ram Offset 0x1820a6950
		Virtual Method Slot: 65535

	Method: set_initiated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x020A5E50
		Ram Offset 0x1820a6a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BA430
		Ram Offset 0x1839bb030
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BA470
		Ram Offset 0x1839bb070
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
	Method: SetBones:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BA1C0
		Ram Offset 0x1839badc0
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
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B93E0
		Ram Offset 0x1839b9fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: SetLimbOrientation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BA220
		Ram Offset 0x1839bae20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: upper
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: lower
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: last
			Type: UnityEngine.Vector3
			Default Value: 
	Method: LimitBend:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B9AB0
		Ram Offset 0x1839ba6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solverWeight
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: positionWeight
			Type: System.Single
			Default Value: 
	Method: GetDir:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x039B8CF0
		Ram Offset 0x1839b98f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: OrthoToLimb:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x039BA0B0
		Ram Offset 0x1839bacb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
		Parameter 1:
			Name: tangent
			Type: UnityEngine.Vector3
			Default Value: 
	Method: OrthoToBone1:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x039B9FA0
		Ram Offset 0x1839baba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
		Parameter 1:
			Name: tangent
			Type: UnityEngine.Vector3
			Default Value: 