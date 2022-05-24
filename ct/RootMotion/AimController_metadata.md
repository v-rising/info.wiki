Type: RootMotion.FinalIK.AimController:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.AimController/<TurnToTarget>d__33

	Field: ik
		Type: RootMotion.FinalIK.AimIK
		Offset in Defining Type: 0x18
		Has Default: False

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: target
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: targetSwitchSmoothTime
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: weightSmoothTime
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: smoothTurnTowardsTarget
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: maxRadiansDelta
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: maxMagnitudeDelta
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: slerpSpeed
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: pivotOffsetFromRoot
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x48
		Has Default: False

	Field: minDistance
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: offset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x58
		Has Default: False

	Field: maxRootAngle
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: turnToTarget
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: turnToTargetTime
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: useAnimatedAimDirection
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Field: animatedAimDirection
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x74
		Has Default: False

	Field: lastTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: switchWeight
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: switchWeightV
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: weightV
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: lastPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x94
		Has Default: False

	Field: dir
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: lastSmoothTowardsTarget
		Type: System.Boolean
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: turningToTarget
		Type: System.Boolean
		Offset in Defining Type: 0xAD
		Has Default: False

	Field: turnToTargetMlp
		Type: System.Single
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: turnToTargetMlpV
		Type: System.Single
		Offset in Defining Type: 0xB4
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051658C0
		Ram Offset 0x185166ac0
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05164B50
		Ram Offset 0x185165d50
		Virtual Method Slot: 65535

	Method: get_pivot:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x05165AD0
		Ram Offset 0x185166cd0
		Virtual Method Slot: 65535

	Method: ApplyMinDistance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051649E0
		Ram Offset 0x185165be0
		Virtual Method Slot: 65535

	Method: RootRotation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051655D0
		Ram Offset 0x1851667d0
		Virtual Method Slot: 65535

	Method: TurnToTarget:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x051659C0
		Ram Offset 0x185166bc0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05165A30
		Ram Offset 0x185166c30
		Virtual Method Slot: 65535
