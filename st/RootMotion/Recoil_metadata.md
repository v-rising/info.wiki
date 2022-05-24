Type: RootMotion.FinalIK.Recoil:
	Base Class: 
		RootMotion.FinalIK.OffsetModifier

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.Recoil/RecoilOffset
		RootMotion.FinalIK.Recoil/Handedness

	Field: aimIK
		Type: RootMotion.FinalIK.AimIK
		Offset in Defining Type: 0x30
		Has Default: False

	Field: aimIKSolvedLast
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: handedness
		Type: RootMotion.FinalIK.Recoil/Handedness
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: twoHanded
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: recoilWeight
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x48
		Has Default: False

	Field: magnitudeRandom
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: rotationRandom
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x54
		Has Default: False

	Field: handRotationOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x60
		Has Default: False

	Field: blendTime
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: offsets
		Type: RootMotion.FinalIK.Recoil/RecoilOffset[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: rotationOffset
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x78
		Has Default: False

	Field: magnitudeMlp
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: endTime
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: handRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x90
		Has Default: False

	Field: secondaryHandRelativeRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: randomRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: length
		Type: System.Single
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: initiated
		Type: System.Boolean
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: blendWeight
		Type: System.Single
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: w
		Type: System.Single
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: primaryHandRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: handRotationsSet
		Type: System.Boolean
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: aimIKAxis
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xE4
		Has Default: False

	Method: get_isFinished:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0387B940
		Ram Offset 0x18387c540
		Virtual Method Slot: 65535

	Method: SetHandRotations:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387B890
		Ram Offset 0x18387c490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leftHandRotation
			Type: UnityEngine.Quaternion
			Default Value: 
		Parameter 1:
			Name: rightHandRotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: Fire:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387A540
		Ram Offset 0x18387b140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: magnitude
			Type: System.Single
			Default Value: 
	Method: OnModifyOffset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0387A9D0
		Ram Offset 0x18387b5d0
		Virtual Method Slot: 4

	Method: AfterFBBIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387A390
		Ram Offset 0x18387af90
		Virtual Method Slot: 65535

	Method: AfterAimIK:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387A340
		Ram Offset 0x18387af40
		Virtual Method Slot: 65535

	Method: get_primaryHandEffector:
		Accessibility: Private
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x0387B960
		Ram Offset 0x18387c560
		Virtual Method Slot: 65535

	Method: get_secondaryHandEffector:
		Accessibility: Private
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x0387BA00
		Ram Offset 0x18387c600
		Virtual Method Slot: 65535

	Method: get_primaryHand:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x0387B9B0
		Ram Offset 0x18387c5b0
		Virtual Method Slot: 65535

	Method: get_secondaryHand:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x0387BA50
		Ram Offset 0x18387c650
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0387A6E0
		Ram Offset 0x18387b2e0
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387B8C0
		Ram Offset 0x18387c4c0
		Virtual Method Slot: 65535
