Type: ProjectM.QuadrupedSecondaryAnimationHandler:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Static Field: FloatTurnFactor
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FloatHeadAimAngle
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: FloatAngleToMouseDirection
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: FloatAngleToTargetDirection
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Static Field: FloatSoftAngleToTarget
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: FloatSoftAngleToMouse
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: IsMount
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: FloatVelocityDirection
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SoftAdditiveTurnSpeed
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Static Field: FloatVelocity
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Static Field: BoolFreeFeet
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SoftIdleTurnSpeed
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DirectionBufferSize
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: TurnLeanFactor
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LeanClampedAt
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: LeftFrontLegIK
		Type: RootMotion.FinalIK.LegIK
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RightFrontLegIK
		Type: RootMotion.FinalIK.LegIK
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LeftBackLegIK
		Type: RootMotion.FinalIK.LegIK
		Offset in Defining Type: 0x40
		Has Default: False

	Field: RightBackLegIK
		Type: RootMotion.FinalIK.LegIK
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LockFeetInIdle
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: FeetLockBlendDuration
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: LockTranslation
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LockRotation
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Field: HeadAimSpeed
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: _Animator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _Transform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _LegIKs
		Type: RootMotion.FinalIK.LegIK[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _DirectionBuffer
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _LockFeet
		Type: System.Boolean
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _LockInstant
		Type: System.Boolean
		Offset in Defining Type: 0x81
		Has Default: False

	Field: _UnlockInstant
		Type: System.Boolean
		Offset in Defining Type: 0x82
		Has Default: False

	Field: _FeetLockCallOneShot
		Type: System.Boolean
		Offset in Defining Type: 0x83
		Has Default: False

	Field: _AimTargetWorldPos
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x84
		Has Default: False

	Field: _AimAngle
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _TurnFactor
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Field: _SoftAngleToTarget
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _SoftAngleToMouse
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: _InternalMounterData
		Type: ProjectM.InternalMounterData
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028E57C0
		Ram Offset 0x1828e69c0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028E62B0
		Ram Offset 0x1828e74b0
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028E5C30
		Ram Offset 0x1828e6e30
		Virtual Method Slot: 65535

	Method: GetPosNeg:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x028E5B60
		Ram Offset 0x1828e6d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: right
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: aim
			Type: UnityEngine.Vector3
			Default Value: 
	Method: TransitionIKTranslationWeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028E61D0
		Ram Offset 0x1828e73d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goalWeight
			Type: System.Single
			Default Value: 
	Method: TransitionIKRotationWeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028E6110
		Ram Offset 0x1828e7310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: goalWeight
			Type: System.Single
			Default Value: 
	Method: SetIkTranslationWeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028E60B0
		Ram Offset 0x1828e72b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: SetIkRotationWeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028E6050
		Ram Offset 0x1828e7250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: SetAimTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02251CB0
		Ram Offset 0x182252eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: UnityEngine.Vector3
			Default Value: 
	Method: LockFeet:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E5D60
		Ram Offset 0x1828e6f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instant
			Type: System.Boolean
			Default Value: 
	Method: UnlockFeet:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E6290
		Ram Offset 0x1828e7490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instant
			Type: System.Boolean
			Default Value: 
	Method: FeedMounterData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E5B40
		Ram Offset 0x1828e6d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: velocity
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: angleToMouse
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028E7080
		Ram Offset 0x1828e8280
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028E6ED0
		Ram Offset 0x1828e80d0
		Virtual Method Slot: 65535
