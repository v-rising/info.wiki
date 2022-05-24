Type: RootMotion.FinalIK.Finger:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.Finger/DOF

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: rotationWeight
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: rotationDOF
		Type: RootMotion.FinalIK.Finger/DOF
		Offset in Defining Type: 0x18
		Has Default: False

	Field: fixBone1Twist
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: bone1
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: bone2
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: bone3
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: tip
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: target
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <initiated>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: solver
		Type: RootMotion.FinalIK.IKSolverLimb
		Offset in Defining Type: 0x50
		Has Default: False

	Field: bone3RelativeToTarget
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x58
		Has Default: False

	Field: bone3DefaultLocalPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x68
		Has Default: False

	Field: bone3DefaultLocalRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x74
		Has Default: False

	Field: bone1Axis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x84
		Has Default: False

	Field: tipAxis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x90
		Has Default: False

	Field: bone1TwistAxis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x9C
		Has Default: False

	Method: get_initiated:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0082E730
		Ram Offset 0x18082f330
		Virtual Method Slot: 65535

	Method: set_initiated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018BF050
		Ram Offset 0x1818bfc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IKPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x039AB130
		Ram Offset 0x1839abd30
		Virtual Method Slot: 65535

	Method: set_IKPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AB190
		Ram Offset 0x1839abd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: get_IKRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x039AB160
		Ram Offset 0x1839abd60
		Virtual Method Slot: 65535

	Method: set_IKRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AB1C0
		Ram Offset 0x1839abdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039AA730
		Ram Offset 0x1839ab330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039A9FC0
		Ram Offset 0x1839aabc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hand
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039A9ED0
		Ram Offset 0x1839aaad0
		Virtual Method Slot: 65535

	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AA850
		Ram Offset 0x1839ab450
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AA930
		Ram Offset 0x1839ab530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: masterWeight
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AB110
		Ram Offset 0x1839abd10
		Virtual Method Slot: 65535
