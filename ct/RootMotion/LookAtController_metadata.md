Type: RootMotion.FinalIK.LookAtController:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: ik
		Type: RootMotion.FinalIK.LookAtIK
		Offset in Defining Type: 0x18
		Has Default: False

	Field: target
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: offset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: targetSwitchSmoothTime
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: weightSmoothTime
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: smoothTurnTowardsTarget
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: maxRadiansDelta
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: maxMagnitudeDelta
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: slerpSpeed
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: pivotOffsetFromRoot
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x50
		Has Default: False

	Field: minDistance
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: maxRootAngle
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: lastTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x68
		Has Default: False

	Field: switchWeight
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: switchWeightV
		Type: System.Single
		Offset in Defining Type: 0x74
		Has Default: False

	Field: weightV
		Type: System.Single
		Offset in Defining Type: 0x78
		Has Default: False

	Field: lastPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: dir
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x88
		Has Default: False

	Field: lastSmoothTowardsTarget
		Type: System.Boolean
		Offset in Defining Type: 0x94
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FECE90
		Ram Offset 0x184fee090
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEC260
		Ram Offset 0x184fed460
		Virtual Method Slot: 65535

	Method: get_pivot:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04FECFD0
		Ram Offset 0x184fee1d0
		Virtual Method Slot: 65535

	Method: ApplyMinDistance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FEC0F0
		Ram Offset 0x184fed2f0
		Virtual Method Slot: 65535

	Method: RootRotation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FECC00
		Ram Offset 0x184fede00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FECF60
		Ram Offset 0x184fee160
		Virtual Method Slot: 65535
