Type: ProjectM.VampireSecondaryAnimationHandler:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.VampireSecondaryAnimationHandler/StanceMovementDirectionSet
		ProjectM.VampireSecondaryAnimationHandler/StanceSet

	Static Field: _PointArray
		Type: UnityEngine.Vector2[]
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: MaleRunStanceSet
		Type: ProjectM.VampireSecondaryAnimationHandler/StanceSet
		Offset in Defining Type: 0x8
		Has Default: False

	Field: FeetCycleOffset
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LeftLegIK
		Type: RootMotion.FinalIK.LimbIK
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RightLegIK
		Type: RootMotion.FinalIK.LimbIK
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LeftArmIK
		Type: RootMotion.FinalIK.LimbIK
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RightArmIK
		Type: RootMotion.FinalIK.LimbIK
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SpineIK
		Type: RootMotion.FinalIK.CCDIK
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ChestIK
		Type: RootMotion.FinalIK.AimIK
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SpineIKTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _LeanBendTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ChestAimTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _ChestIKBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ChestBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _PelvisIKBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ChestAimWeight
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _MeleeTwistLayerIndex
		Type: System.Int32
		Offset in Defining Type: 0x84
		Has Default: False

	Static Field: BoolIsInNullA
		Type: System.Int32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _HorseCollider
		Type: MagicaCloth.MagicaCapsuleCollider
		Offset in Defining Type: 0x88
		Has Default: False

	Static Field: FloatNoZeroInstantInputX
		Type: System.Int32
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: ProceduralMountSystemBlendInDuration
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Static Field: FloatNoZeroInstantInputY
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ProceduralMountSystemBlendOutDuration
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Static Field: FloatUnarmedLocomotionCycleOffset
		Type: System.Int32
		Offset in Defining Type: 0x94
		Has Default: False

	Static Field: FloatSpearLocomotionCycleOffset
		Type: System.Int32
		Offset in Defining Type: 0x98
		Has Default: False

	Field: BendOffsetDuringIdle
		Type: System.Single
		Offset in Defining Type: 0x98
		Has Default: False

	Static Field: FloatSwordLocomotionCycleOffset
		Type: System.Int32
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: BendOffsetDuringTrot
		Type: System.Single
		Offset in Defining Type: 0x9C
		Has Default: False

	Static Field: FloatScytheLocomotionCycleOffset
		Type: System.Int32
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: BendOffsetDuringGallop
		Type: System.Single
		Offset in Defining Type: 0xA0
		Has Default: False

	Static Field: FloatCrossbowLocomotionCycleOffset
		Type: System.Int32
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: LeanStrength
		Type: System.Single
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: MountMovementPhase
		Type: System.Int32
		Offset in Defining Type: 0xA8
		Has Default: False

	Static Field: FloatMaceLocomotionCycleOffset
		Type: System.Int32
		Offset in Defining Type: 0xA8
		Has Default: False

	Static Field: FloatSlasherLocomotionCycleOffset
		Type: System.Int32
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: MountAnimator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0xB0
		Has Default: False

	Static Field: BoolMounting
		Type: System.Int32
		Offset in Defining Type: 0xB0
		Has Default: False

	Static Field: BoolFiringCrossbow
		Type: System.Int32
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: _LeanValue
		Type: System.Single
		Offset in Defining Type: 0xB8
		Has Default: False

	Static Field: FloatVelocity
		Type: System.Int32
		Offset in Defining Type: 0xB8
		Has Default: False

	Static Field: FloatSoftAngleToTarget
		Type: System.Int32
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: _BendValue
		Type: System.Single
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: FeetPullStrength
		Type: System.Single
		Offset in Defining Type: 0xC0
		Has Default: False

	Static Field: FloatSoftAngleToMouse
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: AngleDivider
		Type: System.Single
		Offset in Defining Type: 0xC4
		Has Default: False

	Static Field: FloatAngleToMouseDirection
		Type: System.Int32
		Offset in Defining Type: 0xC4
		Has Default: False

	Static Field: FloatChestTurnAngle
		Type: System.Int32
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: CombatTransitionDuration
		Type: System.Single
		Offset in Defining Type: 0xC8
		Has Default: False

	Static Field: FloatLookAngle
		Type: System.Int32
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: ForwardLockDuration
		Type: System.Single
		Offset in Defining Type: 0xCC
		Has Default: False

	Static Field: FloatHeadBendAngle
		Type: System.Int32
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: BackwardLockDuration
		Type: System.Single
		Offset in Defining Type: 0xD0
		Has Default: False

	Static Field: FloatMeleeTwistX
		Type: System.Int32
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: StrafeLockDuration
		Type: System.Single
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: ForwardDiagonalLockDuration
		Type: System.Single
		Offset in Defining Type: 0xD8
		Has Default: False

	Static Field: FloatMeleeTwistY
		Type: System.Int32
		Offset in Defining Type: 0xD8
		Has Default: False

	Static Field: BoolIsInCombat
		Type: System.Int32
		Offset in Defining Type: 0xDC
		Has Default: False

	Field: BackwardDiagonalLockDuration
		Type: System.Single
		Offset in Defining Type: 0xDC
		Has Default: False

	Field: ForwardBlendOutDuration
		Type: System.Single
		Offset in Defining Type: 0xE0
		Has Default: False

	Static Field: BoolIsInNullAbility
		Type: System.Int32
		Offset in Defining Type: 0xE0
		Has Default: False

	Static Field: FloatTrueAbsoluteAngleToTarget
		Type: System.Int32
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: BackwardBlendOutDuration
		Type: System.Single
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: StrafeBlendOutDuration
		Type: System.Single
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: ForwardDiagonalBlendOutDuration
		Type: System.Single
		Offset in Defining Type: 0xEC
		Has Default: False

	Field: BackwardDiagonalBlendOutDuration
		Type: System.Single
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _Animator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _Transform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _LockLeftFoot
		Type: System.Boolean
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _LockRightFoot
		Type: System.Boolean
		Offset in Defining Type: 0x109
		Has Default: False

	Field: _LockLeftFootInstant
		Type: System.Boolean
		Offset in Defining Type: 0x10A
		Has Default: False

	Field: _LockRightFootInstant
		Type: System.Boolean
		Offset in Defining Type: 0x10B
		Has Default: False

	Field: _UnlockLeftFootInstant
		Type: System.Boolean
		Offset in Defining Type: 0x10C
		Has Default: False

	Field: _UnlockRightFootInstant
		Type: System.Boolean
		Offset in Defining Type: 0x10D
		Has Default: False

	Field: _LockFeetCallOneShot
		Type: System.Boolean
		Offset in Defining Type: 0x10E
		Has Default: False

	Field: _ReadyForLeftLock
		Type: System.Boolean
		Offset in Defining Type: 0x10F
		Has Default: False

	Field: _ReadyForRightLock
		Type: System.Boolean
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _LockDuration
		Type: System.Single
		Offset in Defining Type: 0x114
		Has Default: False

	Field: _LockTime
		Type: System.Single
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _BlendOutDuration
		Type: System.Single
		Offset in Defining Type: 0x11C
		Has Default: False

	Field: _PullFeet
		Type: System.Single
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _ReadyToFeetPull
		Type: System.Boolean
		Offset in Defining Type: 0x124
		Has Default: False

	Field: _SpineIKStrength
		Type: System.Single
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _SpineBendTransform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _SpineLeanTransform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _LeftArmIkStrength
		Type: System.Single
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _RightArmIkStrength
		Type: System.Single
		Offset in Defining Type: 0x144
		Has Default: False

	Field: _ActiveStanceSet
		Type: ProjectM.VampireSecondaryAnimationHandler/StanceSet
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _MountColliders
		Type: UnityEngine.CapsuleCollider[]
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: _MountedCrossbowAdditiveChestStrength
		Type: System.Single
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: _HybridModelAnimationComponent
		Type: ProjectM.Hybrid.HybridModelAnimationComponent
		Offset in Defining Type: 0x1D8
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A8BF50
		Ram Offset 0x184a8cb50
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A8E2F0
		Ram Offset 0x184a8eef0
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A8C440
		Ram Offset 0x184a8d040
		Virtual Method Slot: 65535

	Method: TransitionIKTranslationWeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A8DDC0
		Ram Offset 0x184a8e9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: legIK
			Type: RootMotion.FinalIK.LimbIK
			Default Value: 
		Parameter 1:
			Name: goalWeight
			Type: System.Single
			Default Value: 
	Method: TransitionIKRotationWeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A8DD50
		Ram Offset 0x184a8e950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: legIK
			Type: RootMotion.FinalIK.LimbIK
			Default Value: 
		Parameter 1:
			Name: goalWeight
			Type: System.Single
			Default Value: 
	Method: SetIkTranslationWeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A8DD20
		Ram Offset 0x184a8e920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: legIK
			Type: RootMotion.FinalIK.LimbIK
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: SetIkRotationWeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A8DCF0
		Ram Offset 0x184a8e8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: legIK
			Type: RootMotion.FinalIK.LimbIK
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: LockFeet:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A8DB20
		Ram Offset 0x184a8e720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lockLeft
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: lockRight
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: instant
			Type: System.Boolean
			Default Value: 
	Method: UnlockFeet:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A8DE30
		Ram Offset 0x184a8ea30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unlockLeft
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: unlockRight
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: instant
			Type: System.Boolean
			Default Value: 
	Method: UpdateMountColliders:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A8DE60
		Ram Offset 0x184a8ea60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: CapsuleColliders
			Type: UnityEngine.CapsuleCollider[]
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A8F200
		Ram Offset 0x184a8fe00
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A8E8F0
		Ram Offset 0x184a8f4f0
		Virtual Method Slot: 65535
