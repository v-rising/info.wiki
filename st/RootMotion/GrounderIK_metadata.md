Type: RootMotion.FinalIK.GrounderIK:
	Base Class: 
		RootMotion.FinalIK.Grounder

	Interfaces:

	Field: legs
		Type: RootMotion.FinalIK.IK[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: pelvis
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x48
		Has Default: False

	Field: characterRoot
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x50
		Has Default: False

	Field: rootRotationWeight
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: rootRotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: maxRootRotationAngle
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: feet
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: footRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: animatedPelvisLocalPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x78
		Has Default: False

	Field: solvedPelvisLocalPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x84
		Has Default: False

	Field: solvedFeet
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Field: solved
		Type: System.Boolean
		Offset in Defining Type: 0x94
		Has Default: False

	Field: lastWeight
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: characterRootRigidbody
		Type: UnityEngine.Rigidbody
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039AFE00
		Ram Offset 0x1839b0a00
		Virtual Method Slot: 5

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039AFDC0
		Ram Offset 0x1839b09c0
		Virtual Method Slot: 6

	Method: ResetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AFE40
		Ram Offset 0x1839b0a40
		Virtual Method Slot: 4

	Method: IsReadyToInitiate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x039AF2D0
		Ram Offset 0x1839afed0
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AF6E0
		Ram Offset 0x1839b02e0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B02E0
		Ram Offset 0x1839b0ee0
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AED30
		Ram Offset 0x1839af930
		Virtual Method Slot: 65535

	Method: OnSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AFA50
		Ram Offset 0x1839b0650
		Virtual Method Slot: 65535

	Method: SetLegIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AFE60
		Ram Offset 0x1839b0a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnPostSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AF820
		Ram Offset 0x1839b0420
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039AF4B0
		Ram Offset 0x1839b00b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B0730
		Ram Offset 0x1839b1330
		Virtual Method Slot: 65535
