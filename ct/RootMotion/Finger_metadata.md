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
		File Offset 0x00C76AF0
		Ram Offset 0x180c77cf0
		Virtual Method Slot: 65535

	Method: set_initiated:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01305CE0
		Ram Offset 0x181306ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IKPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x050CE890
		Ram Offset 0x1850cfa90
		Virtual Method Slot: 65535

	Method: set_IKPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CE8F0
		Ram Offset 0x1850cfaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: get_IKRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x050CE8C0
		Ram Offset 0x1850cfac0
		Virtual Method Slot: 65535

	Method: set_IKRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CE920
		Ram Offset 0x1850cfb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x050CDE90
		Ram Offset 0x1850cf090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CD720
		Ram Offset 0x1850ce920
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
		File Offset 0x050CD630
		Ram Offset 0x1850ce830
		Virtual Method Slot: 65535

	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CDFB0
		Ram Offset 0x1850cf1b0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CE090
		Ram Offset 0x1850cf290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: masterWeight
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CE870
		Ram Offset 0x1850cfa70
		Virtual Method Slot: 65535
