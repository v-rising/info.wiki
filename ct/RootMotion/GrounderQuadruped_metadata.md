Type: RootMotion.FinalIK.GrounderQuadruped:
	Base Class: 
		RootMotion.FinalIK.Grounder

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.GrounderQuadruped/Foot

	Field: forelegSolver
		Type: RootMotion.FinalIK.Grounding
		Offset in Defining Type: 0x40
		Has Default: False

	Field: rootRotationWeight
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: minRootRotation
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: maxRootRotation
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: rootRotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: maxLegOffset
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: maxForeLegOffset
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: maintainHeadRotationWeight
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: characterRoot
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x68
		Has Default: False

	Field: pelvis
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x70
		Has Default: False

	Field: lastSpineBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x78
		Has Default: False

	Field: head
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: legs
		Type: RootMotion.FinalIK.IK[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: forelegs
		Type: RootMotion.FinalIK.IK[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: gravity
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x98
		Has Default: False

	Field: feet
		Type: RootMotion.FinalIK.GrounderQuadruped/Foot[]
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: animatedPelvisLocalPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: animatedPelvisLocalRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: animatedHeadLocalRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: solvedPelvisLocalPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xDC
		Has Default: False

	Field: solvedPelvisLocalRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: solvedHeadLocalRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: solvedFeet
		Type: System.Int32
		Offset in Defining Type: 0x108
		Has Default: False

	Field: solved
		Type: System.Boolean
		Offset in Defining Type: 0x10C
		Has Default: False

	Field: angle
		Type: System.Single
		Offset in Defining Type: 0x110
		Has Default: False

	Field: forefeetRoot
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x118
		Has Default: False

	Field: headRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x120
		Has Default: False

	Field: lastWeight
		Type: System.Single
		Offset in Defining Type: 0x130
		Has Default: False

	Field: characterRootRigidbody
		Type: UnityEngine.Rigidbody
		Offset in Defining Type: 0x138
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D5A90
		Ram Offset 0x1850d6c90
		Virtual Method Slot: 5

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D5A50
		Ram Offset 0x1850d6c50
		Virtual Method Slot: 6

	Method: ResetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D5AD0
		Ram Offset 0x1850d6cd0
		Virtual Method Slot: 4

	Method: IsReadyToInitiate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x050D4B20
		Ram Offset 0x1850d5d20
		Virtual Method Slot: 65535

	Method: IsReadyToInitiateLegs:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x050D4990
		Ram Offset 0x1850d5b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ikComponents
			Type: RootMotion.FinalIK.IK[]
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D4DA0
		Ram Offset 0x1850d5fa0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D6530
		Ram Offset 0x1850d7730
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D4580
		Ram Offset 0x1850d5780
		Virtual Method Slot: 65535

	Method: InitiateFeet:
		Accessibility: Private
		Return Type: UnityEngine.Transform[]
		File Offset 0x050D4140
		Ram Offset 0x1850d5340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ikComponents
			Type: RootMotion.FinalIK.IK[]
			Default Value: 
		Parameter 1:
			Name: f
			Type: RootMotion.FinalIK.GrounderQuadruped/Foot[]
			Default Value: 
		Parameter 2:
			Name: indexOffset
			Type: System.Int32
			Default Value: 
	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D4C70
		Ram Offset 0x1850d5e70
		Virtual Method Slot: 65535

	Method: RootRotation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D5B10
		Ram Offset 0x1850d6d10
		Virtual Method Slot: 65535

	Method: OnSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D5180
		Ram Offset 0x1850d6380
		Virtual Method Slot: 65535

	Method: UpdateForefeetRoot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D6220
		Ram Offset 0x1850d7420
		Virtual Method Slot: 65535

	Method: SetFootIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D6080
		Ram Offset 0x1850d7280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: foot
			Type: RootMotion.FinalIK.GrounderQuadruped/Foot
			Default Value: 
		Parameter 1:
			Name: maxOffset
			Type: System.Single
			Default Value: 
	Method: OnPostSolverUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D4E20
		Ram Offset 0x1850d6020
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D4D60
		Ram Offset 0x1850d5f60
		Virtual Method Slot: 65535

	Method: DestroyLegs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050D3F20
		Ram Offset 0x1850d5120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ikComponents
			Type: RootMotion.FinalIK.IK[]
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050D66B0
		Ram Offset 0x1850d78b0
		Virtual Method Slot: 65535
