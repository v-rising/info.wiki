Type: VampireSecondaryAnimationHandler


	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void Awake()
		ulong local2 = 0
		this.ForwardBlendOutDuration = 0.0001
		this.BackwardBlendOutDuration = 0.0001
		this.StrafeBlendOutDuration = 0.0001
		this.ForwardDiagonalBlendOutDuration = 0.0001
		this.BackwardDiagonalBlendOutDuration = 0.0001

		UnityEngine.Transform transform = base.transform
		this._Transform = transform

		UnityEngine.Animator component = base.GetComponent<UnityEngine.Animator>()
		this._Animator = component

		RootMotion.FinalIK.CCDIK component2 = base.GetComponent<RootMotion.FinalIK.CCDIK>()
		this._SpineIK = component2

		RootMotion.FinalIK.AimIK component3 = base.GetComponent<RootMotion.FinalIK.AimIK>()
		this._ChestIK = component3

		ProjectM.Hybrid.HybridModelAnimationComponent componentInParent = base.GetComponentInParent<ProjectM.Hybrid.HybridModelAnimationComponent>()
		this._HybridModelAnimationComponent = componentInParent
		UnityEngine.Transform _LeanBendTarget = this._LeanBendTarget

		UnityEngine.Transform parent = _LeanBendTarget.parent
		this._SpineBendTransform = parent
		UnityEngine.Transform _SpineBendTransform = this._SpineBendTransform

		UnityEngine.Transform parent2 = _SpineBendTransform.parent
		this._SpineLeanTransform = parent2
		UnityEngine.Animator _Animator = this._Animator

		System.Int32 layerIndex = _Animator.GetLayerIndex("MeleeTwist") //(String layerName)
		this._MeleeTwistLayerIndex = layerIndex
		ProjectM.VampireSecondaryAnimationHandler/StanceSet maleRunStanceSet = ProjectM.VampireSecondaryAnimationHandler.MaleRunStanceSet
		this._ActiveStanceSet = maleRunStanceSet
		  = .
		this._ActiveStanceSet.Backward = local2
		  = .
		this._ActiveStanceSet.Left = maleRunStanceSet
		  = .
		this._ActiveStanceSet.Right = local2
		  = .
		this._ActiveStanceSet.ForwardLeft = maleRunStanceSet
		  = .
		this._ActiveStanceSet.ForwardRight = local2
		  = .
		this._ActiveStanceSet.BackwardLeft = maleRunStanceSet
		  = .
		this._ActiveStanceSet.BackwardRight = local2
		UnityEngine.CapsuleCollider[] local23 = new UnityEngine.CapsuleCollider[3]
		this._MountColliders = local23

		UnityEngine.Transform[] componentsInChildren = base.GetComponentsInChildren<UnityEngine.Transform>()
		ulong local25 = 0
		System.Int32 length = componentsInChildren.Length

		if (local25 < length)
		    UnityEngine.Transform transform2 = componentsInChildren[local25]

		    System.String name = transform2.name

		    System.Boolean boolean = System.String.Equals(name, "MountCollider01") //(String a, String b)

		    if (boolean == False)

		        System.String name2 = transform2.name

		        System.Boolean boolean2 = System.String.Equals(name2, "MountCollider02") //(String a, String b)

		        if (boolean2 == False)

		            System.String name3 = transform2.name

		            System.Boolean boolean3 = System.String.Equals(name3, "MountCollider03") //(String a, String b)

		            if (boolean3 == False)
                        goto INSN_184A8CFCC
                    endif

		            UnityEngine.CapsuleCollider component4 = transform2.GetComponent<UnityEngine.CapsuleCollider>()
		            transform2. = component4
		            local25 += 1
		        endif
                

		        UnityEngine.CapsuleCollider component5 = transform2.GetComponent<UnityEngine.CapsuleCollider>()
		        transform2. = component5
		        local25 += 1
		    endif
            

		    UnityEngine.CapsuleCollider component6 = transform2.GetComponent<UnityEngine.CapsuleCollider>()
		    transform2. = component6

		    INSN_184A8CFCC:
		    local25 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void Update()
		UnityEngine.Animator _Animator = this._Animator
		System.Int32 boolIsInNullA = ProjectM.VampireSecondaryAnimationHandler.BoolIsInNullA

		System.Boolean bool = _Animator.GetBool(boolIsInNullA) //(Int32 id)

		if (bool == False)
		    UnityEngine.Animator _Animator2 = this._Animator
		    System.Int32 floatNoZeroInstantInputX = ProjectM.VampireSecondaryAnimationHandler.FloatNoZeroInstantInputX

		    System.Single float = _Animator2.GetFloat(floatNoZeroInstantInputX) //(Int32 id)
		    UnityEngine.Animator _Animator3 = this._Animator
		    System.Int32 floatNoZeroInstantInputY = ProjectM.VampireSecondaryAnimationHandler.FloatNoZeroInstantInputY

		    System.Single float2 = _Animator3.GetFloat(floatNoZeroInstantInputY) //(Int32 id)
		    ulong local13 = 0
		    UnityEngine.Vector2[] _PointArray = ProjectM.VampireSecondaryAnimationHandler._PointArray

		    if (local13 < _PointArray.Length)
		        UnityEngine.Vector2[] _PointArray2 = ProjectM.VampireSecondaryAnimationHandler._PointArray
		        UnityEngine.Vector2 vector2 = _PointArray2[local13]

		        System.Single single = UnityEngine.Vector2.SqrMagnitude(_PointArray2) //(Vector2 a)
		        local13 += 1
		    endif
            
		    ProjectM.Hybrid.HybridModelAnimationComponent _HybridModelAnimationComponent = this._HybridModelAnimationComponent
		    System.Int32 endStance = _HybridModelAnimationComponent.EndStance

		    if (local13 > 19)
                goto INSN_184A8F2E0
            endif
		    _PointArray += constant42

		    if (endStance == 1)
                goto INSN_184A8F12B
            endif

		    if (endStance != 2)
                goto INSN_184A8F13C
            endif
		      = this.
		    this._ReadyForLeftLock = False

		    INSN_184A8F12B:
		    this._ReadyForLeftLock = True

		    INSN_184A8F13C:
		    System.Single forwardLockDuration = this.ForwardLockDuration
		    this._LockDuration = forwardLockDuration

		    if (endStance == 1)
                goto INSN_184A8F172
            endif

		    if (endStance != 2)
                goto INSN_184A8F183
            endif
		    this._ReadyForLeftLock = True

		    INSN_184A8F172:
		    this._ReadyForLeftLock = False

		    INSN_184A8F183:
		    System.Single backwardLockDuration = this.BackwardLockDuration
		    this._LockDuration = backwardLockDuration

		    if (endStance == 1)
                goto INSN_184A8F1B0
            endif

		    if (endStance != 2)
                goto INSN_184A8F1C1
            endif

		    INSN_184A8F1B0:
		    this._ReadyForLeftLock = False

		    INSN_184A8F1C1:
		    System.Single strafeLockDuration = this.StrafeLockDuration
		    this._LockDuration = strafeLockDuration

		    if (endStance == 1)
                goto INSN_184A8F1EE
            endif

		    if (endStance != 2)
                goto INSN_184A8F1C1
            endif

		    INSN_184A8F1EE:

		    if (endStance == 1)
                goto INSN_184A8F217
            endif

		    if (endStance != 2)
                goto INSN_184A8F228
            endif
		    this._ReadyForLeftLock = False

		    INSN_184A8F217:
		    this._ReadyForLeftLock = True

		    INSN_184A8F228:
		    System.Single forwardDiagonalLockDuration = this.ForwardDiagonalLockDuration
		    this._LockDuration = forwardDiagonalLockDuration

		    if (endStance == 1)
                goto INSN_184A8F25E
            endif

		    if (endStance != 2)
                goto INSN_184A8F2C1
            endif
		    this._ReadyForLeftLock = True

		    INSN_184A8F25E:

		    if (endStance == 1)
                goto INSN_184A8F287
            endif

		    if (endStance != 2)
                goto INSN_184A8F228
            endif
		    this._ReadyForLeftLock = False

		    INSN_184A8F287:

		    if (endStance == 1)
                goto INSN_184A8F2B0
            endif

		    if (endStance != 2)
                goto INSN_184A8F2C1
            endif
		    this._ReadyForLeftLock = True

		    INSN_184A8F2B0:
		    System.Single rFDBack = this._ActiveStanceSet.BackwardRight.RFDBack
		    this._ReadyForLeftLock = False

		    INSN_184A8F2C1:
		    System.Single backwardDiagonalLockDuration = this.BackwardDiagonalLockDuration
		    this._LockDuration = backwardDiagonalLockDuration
		    System.Single backwardDiagonalBlendOutDuration = this.BackwardDiagonalBlendOutDuration
		    this._BlendOutDuration = backwardDiagonalBlendOutDuration

		    INSN_184A8F2E0:
		    UnityEngine.Animator _Animator4 = this._Animator
		    System.Int32 floatUnarmedLocomotionCycleOffset = ProjectM.VampireSecondaryAnimationHandler.FloatUnarmedLocomotionCycleOffset

		    _Animator4.SetFloat(floatUnarmedLocomotionCycleOffset, rFDBack) //(Int32 id, Single value)
		    UnityEngine.Animator _Animator5 = this._Animator
		    System.Int32 floatSpearLocomotionCycleOffset = ProjectM.VampireSecondaryAnimationHandler.FloatSpearLocomotionCycleOffset

		    _Animator5.SetFloat(floatSpearLocomotionCycleOffset, rFDBack) //(Int32 id, Single value)
		    UnityEngine.Animator _Animator6 = this._Animator
		    System.Int32 floatSwordLocomotionCycleOffset = ProjectM.VampireSecondaryAnimationHandler.FloatSwordLocomotionCycleOffset

		    _Animator6.SetFloat(floatSwordLocomotionCycleOffset, rFDBack) //(Int32 id, Single value)
		    UnityEngine.Animator _Animator7 = this._Animator
		    System.Int32 floatScytheLocomotionCycleOffset = ProjectM.VampireSecondaryAnimationHandler.FloatScytheLocomotionCycleOffset

		    _Animator7.SetFloat(floatScytheLocomotionCycleOffset, rFDBack) //(Int32 id, Single value)
		    UnityEngine.Animator _Animator8 = this._Animator
		    System.Int32 floatCrossbowLocomotionCycleOffset = ProjectM.VampireSecondaryAnimationHandler.FloatCrossbowLocomotionCycleOffset

		    _Animator8.SetFloat(floatCrossbowLocomotionCycleOffset, rFDBack) //(Int32 id, Single value)
		    UnityEngine.Animator _Animator9 = this._Animator
		    System.Int32 floatMaceLocomotionCycleOffset = ProjectM.VampireSecondaryAnimationHandler.FloatMaceLocomotionCycleOffset

		    _Animator9.SetFloat(floatMaceLocomotionCycleOffset, rFDBack) //(Int32 id, Single value)
		    UnityEngine.Animator _Animator10 = this._Animator
		    System.Int32 floatSlasherLocomotionCycleOffset = ProjectM.VampireSecondaryAnimationHandler.FloatSlasherLocomotionCycleOffset

		    _Animator10.SetFloat(floatSlasherLocomotionCycleOffset, rFDBack) //(Int32 id, Single value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void LateUpdate()
		System.Single proceduralMountSystemBlendInDuration = this.ProceduralMountSystemBlendInDuration
		ulong local2 = 0
		UnityEngine.Animator _Animator = this._Animator
		System.Single local4 = proceduralMountSystemBlendInDuration * 5
		ulong local5 = 0
		System.Int32 boolMounting = ProjectM.VampireSecondaryAnimationHandler.BoolMounting

		System.Boolean bool = _Animator.GetBool(boolMounting) //(Int32 id)
		ulong local13 = 0

		if (bool == False)
		    UnityEngine.CapsuleCollider[] _MountColliders = this._MountColliders
		    System.Int32 length = _MountColliders.Length

		    if (local13 >= length)
                goto INSN_184A8D2FB
            endif
		    UnityEngine.CapsuleCollider capsuleCollider = _MountColliders[local13]

		    UnityEngine.Transform transform = capsuleCollider.transform

		    UnityEngine.Vector3 position = capsuleCollider.position
		    System.Single single = position.z

		    transform.set_position()
		    local13 += 1
		endif
        
		ProjectM.Hybrid.HybridModelAnimationComponent _HybridModelAnimationComponent = this._HybridModelAnimationComponent

		if (_HybridModelAnimationComponent.MountedSpineIK == local13)
            goto INSN_184A8D25E
        endif

		INSN_184A8D25E:

		if (_HybridModelAnimationComponent.MountedLeftArmIK == local13)
            goto INSN_184A8D27E
        endif

		INSN_184A8D27E:

		if (_HybridModelAnimationComponent.MountedRightArmIK == local13)
            goto INSN_184A8D29A
        endif

		INSN_184A8D29A:
		UnityEngine.Animator _Animator2 = this._Animator
		System.Int32 boolFiringCrossbow = ProjectM.VampireSecondaryAnimationHandler.BoolFiringCrossbow

		System.Boolean bool2 = _Animator2.GetBool(boolFiringCrossbow) //(Int32 id)

		if (bool2 == False)
            goto INSN_184A8D2FB
        endif

		INSN_184A8D2FB:
		ulong local33 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		deltaTime = local32

		System.Single single2 = UnityEngine.Mathf.MoveTowards(deltaTime, 1, deltaTime) //(Single current, Single target, Single maxDelta)
		ulong local38 = 0
		this._SpineIKStrength = single2

		System.Single deltaTime2 = UnityEngine.Time.deltaTime
		deltaTime = deltaTime2
		deltaTime2 = local37

		System.Single single3 = UnityEngine.Mathf.MoveTowards(deltaTime2, 1, deltaTime) //(Single current, Single target, Single maxDelta)
		ulong local43 = 0
		this._LeftArmIkStrength = single3

		System.Single deltaTime3 = UnityEngine.Time.deltaTime
		deltaTime = deltaTime3
		deltaTime3 = local42

		System.Single single4 = UnityEngine.Mathf.MoveTowards(deltaTime3, 1, deltaTime) //(Single current, Single target, Single maxDelta)
		ulong local48 = 0
		this._RightArmIkStrength = single4

		System.Single deltaTime4 = UnityEngine.Time.deltaTime
		deltaTime = deltaTime4
		deltaTime4 = local47

		System.Single single5 = UnityEngine.Mathf.MoveTowards(deltaTime4, 1, deltaTime) //(Single current, Single target, Single maxDelta)
		RootMotion.FinalIK.CCDIK _SpineIK = this._SpineIK
		this._MountedCrossbowAdditiveChestStrength = single5
		System.Single _SpineIKStrength = this._SpineIKStrength
		System.Single chestAimWeight = this.ChestAimWeight
		RootMotion.FinalIK.IKSolverCCD solver = _SpineIK.solver

		if (_SpineIKStrength > chestAimWeight)
            goto INSN_184A8D3DB
        endif
		_SpineIKStrength = chestAimWeight

		INSN_184A8D3DB:
		solver.IKPositionWeight = _SpineIKStrength
		RootMotion.FinalIK.AimIK _ChestIK = this._ChestIK
		RootMotion.FinalIK.IKSolverAim solver2 = _ChestIK.solver
		System.Single chestAimWeight2 = this.ChestAimWeight
		solver2.IKPositionWeight = chestAimWeight2
		RootMotion.FinalIK.LimbIK leftArmIK = this.LeftArmIK
		RootMotion.FinalIK.IKSolverLimb solver3 = leftArmIK.solver
		System.Single _LeftArmIkStrength = this._LeftArmIkStrength
		solver3.IKPositionWeight = _LeftArmIkStrength
		RootMotion.FinalIK.LimbIK leftArmIK2 = this.LeftArmIK
		RootMotion.FinalIK.IKSolverLimb solver4 = leftArmIK2.solver
		System.Single _LeftArmIkStrength2 = this._LeftArmIkStrength
		solver4.IKRotationWeight = _LeftArmIkStrength2
		RootMotion.FinalIK.LimbIK rightArmIK = this.RightArmIK
		RootMotion.FinalIK.IKSolverLimb solver5 = rightArmIK.solver
		System.Single _RightArmIkStrength = this._RightArmIkStrength
		solver5.IKPositionWeight = _RightArmIkStrength
		RootMotion.FinalIK.LimbIK rightArmIK2 = this.RightArmIK
		RootMotion.FinalIK.IKSolverLimb solver6 = rightArmIK2.solver
		System.Single _RightArmIkStrength2 = this._RightArmIkStrength
		solver6.IKRotationWeight = _RightArmIkStrength2
		UnityEngine.Animator mountAnimator = this.MountAnimator
		ulong local73 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(mountAnimator, local73) //(Object x, Object y)
		System.Single _BendValue = this._BendValue
		ulong local76 = 0

		if (boolean != False)
            goto INSN_184A8D51D
        endif
		this._LeanValue = local13

		System.Single deltaTime5 = UnityEngine.Time.deltaTime
		System.Single local78 = deltaTime5 * 30
		deltaTime = local78
		local78 = _BendValue

		System.Single single6 = UnityEngine.Mathf.MoveTowards(local78, local5, deltaTime) //(Single current, Single target, Single maxDelta)
		MagicaCloth.MagicaCapsuleCollider _HorseCollider = this._HorseCollider
		this._BendValue = single6

		INSN_184A8D51D:
		System.Int32 mountMovementPhase = this.MountMovementPhase

		if (mountMovementPhase == 0)
            goto INSN_184A8D540
        endif

		if (mountMovementPhase == 1)
            goto INSN_184A8D536
        endif

		INSN_184A8D536:

		INSN_184A8D540:
		System.Single bendOffsetDuringIdle = this.BendOffsetDuringIdle

		System.Single deltaTime6 = UnityEngine.Time.deltaTime
		System.Single local88 = deltaTime6 * 30
		deltaTime = local88
		local88 = _BendValue

		System.Single single7 = UnityEngine.Mathf.MoveTowards(local88, bendOffsetDuringIdle, deltaTime) //(Single current, Single target, Single maxDelta)
		UnityEngine.Animator mountAnimator2 = this.MountAnimator
		this._BendValue = 1
		System.Int32 floatVelocity = ProjectM.VampireSecondaryAnimationHandler.FloatVelocity

		System.Single float = mountAnimator2.GetFloat(floatVelocity) //(Int32 id)
		local31 = float
		UnityEngine.Animator mountAnimator3 = this.MountAnimator
		System.Single local96 = local31 / 10
		System.Int32 floatSoftAngleToTarget = ProjectM.VampireSecondaryAnimationHandler.FloatSoftAngleToTarget

		System.Single float2 = mountAnimator3.GetFloat(floatSoftAngleToTarget) //(Int32 id)
		bendOffsetDuringIdle = float2
		UnityEngine.Animator mountAnimator4 = this.MountAnimator
		System.Int32 floatSoftAngleToMouse = ProjectM.VampireSecondaryAnimationHandler.FloatSoftAngleToMouse

		System.Single float3 = mountAnimator4.GetFloat(floatSoftAngleToMouse) //(Int32 id)
		_BendValue = float3
		UnityEngine.Animator mountAnimator5 = this.MountAnimator
		System.Int32 floatAngleToMouseDirection = ProjectM.VampireSecondaryAnimationHandler.FloatAngleToMouseDirection

		System.Single float4 = mountAnimator5.GetFloat(floatAngleToMouseDirection) //(Int32 id)
		System.Single local108 = bendOffsetDuringIdle * this.LeanStrength
		deltaTime = _BendValue
		UnityEngine.Animator _Animator3 = this._Animator
		System.Single local111 = deltaTime / 7.5
		this._LeanValue = local111
		System.Int32 floatChestTurnAngle = ProjectM.VampireSecondaryAnimationHandler.FloatChestTurnAngle

		_Animator3.SetFloat(floatChestTurnAngle, 1) //(Int32 id, Single value)
		UnityEngine.Animator _Animator4 = this._Animator
		System.Single local115 = _BendValue * this._SpineIKStrength
		System.Int32 floatLookAngle = ProjectM.VampireSecondaryAnimationHandler.FloatLookAngle

		_Animator4.SetFloat(floatLookAngle, local115) //(Int32 id, Single value)
		MagicaCloth.MagicaCapsuleCollider _HorseCollider2 = this._HorseCollider

		_HorseCollider2.enabled = True
		System.Single _BendValue2 = this._BendValue
		UnityEngine.Transform _SpineBendTransform = this._SpineBendTransform

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(1, _BendValue2, local5) //(Single x, Single y, Single z)

		_SpineBendTransform.set_localRotation()
		UnityEngine.Transform _SpineLeanTransform = this._SpineLeanTransform

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Euler()

		_SpineLeanTransform.set_localRotation()
		UnityEngine.Animator _Animator5 = this._Animator
		System.Single _BendValue3 = this._BendValue
		System.Single local131 = _BendValue3 * -0.25
		System.Single local132 = local131 * this._SpineIKStrength
		System.Int32 floatHeadBendAngle = ProjectM.VampireSecondaryAnimationHandler.FloatHeadBendAngle

		_Animator5.SetFloat(floatHeadBendAngle, local132) //(Int32 id, Single value)
		System.Single _SpineIKStrength2 = this._SpineIKStrength

		if (_SpineIKStrength2 > local5)
            goto INSN_184A8D93B
        endif
		System.Single chestAimWeight3 = this.ChestAimWeight

		if (chestAimWeight3 <= local5)
            goto INSN_184A8D97F
        endif
		UnityEngine.Transform _ChestIKBone = this._ChestIKBone
		UnityEngine.Transform _SpineIKTarget = this._SpineIKTarget

		UnityEngine.Vector3 position2 = _Animator5.position
		UnityEngine.Transform _ChestIKBone2 = this._ChestIKBone
		System.Single single8 = position2.z

		UnityEngine.Vector3 right = _Animator5.right

		INSN_184A8D93B:
		UnityEngine.Transform _LeanBendTarget = this._LeanBendTarget
		UnityEngine.Transform _SpineIKTarget2 = this._SpineIKTarget

		UnityEngine.Vector3 position3 = _Animator5.position

		_SpineIKTarget2.set_position()

		INSN_184A8D97F:
		UnityEngine.Transform _ChestBone = this._ChestBone
		UnityEngine.Transform _ChestAimTarget = this._ChestAimTarget

		UnityEngine.Transform transform2 = _ChestBone.transform

		UnityEngine.Vector3 position4 = _ChestBone.position
		UnityEngine.Transform _ChestIKBone3 = this._ChestIKBone
		System.Single single9 = position4.z

		UnityEngine.Vector3 up = _ChestBone.up

		_ChestAimTarget.set_position()
		UnityEngine.Animator _Animator6 = this._Animator
		System.Single chestAimWeight4 = this.ChestAimWeight
		System.Int32 _MeleeTwistLayerIndex = this._MeleeTwistLayerIndex

		_Animator6.SetLayerWeight(_MeleeTwistLayerIndex, chestAimWeight4) //(Int32 layerIndex, Single weight)
		UnityEngine.Transform _PelvisIKBone = this._PelvisIKBone

		UnityEngine.Vector3 up2 = _Animator6.up
		System.Single single10 = up2.z
		single9 = chestAimWeight4

		UnityEngine.Vector3 normalized = _Animator6.normalized
		UnityEngine.Animator _Animator7 = this._Animator
		System.Single single11 = normalized.z
		UnityEngine.Transform _Transform = this._Transform
		System.Int32 floatMeleeTwistX = ProjectM.VampireSecondaryAnimationHandler.FloatMeleeTwistX

		UnityEngine.Vector3 right2 = .right
		System.Single single12 = right2.z
		ulong local182 = 0

		System.Single deltaTime7 = UnityEngine.Time.deltaTime

		_Animator7.SetFloatIDDamp()
		UnityEngine.Transform _Transform2 = this._Transform
		UnityEngine.Animator _Animator8 = this._Animator
		System.Int32 floatMeleeTwistY = ProjectM.VampireSecondaryAnimationHandler.FloatMeleeTwistY

		UnityEngine.Vector3 forward = .forward
		System.Single single13 = forward.z
		ulong local190 = 0

		System.Single deltaTime8 = UnityEngine.Time.deltaTime

		_Animator8.SetFloatIDDamp()
		UnityEngine.Animator _Animator9 = this._Animator
		System.Int32 boolIsInCombat = ProjectM.VampireSecondaryAnimationHandler.BoolIsInCombat

		System.Boolean bool3 = _Animator9.GetBool(boolIsInCombat) //(Int32 id)

		if (bool3 == False)
            goto INSN_184A8DD5B
        endif
		UnityEngine.Animator _Animator10 = this._Animator
		System.Int32 boolIsInNullAbility = ProjectM.VampireSecondaryAnimationHandler.BoolIsInNullAbility

		System.Boolean bool4 = _Animator10.GetBool(boolIsInNullAbility) //(Int32 id)

		if (bool4 == False)
            goto INSN_184A8DD5B
        endif
		UnityEngine.Animator _Animator11 = this._Animator
		System.Int32 boolIsInNullA = ProjectM.VampireSecondaryAnimationHandler.BoolIsInNullA

		System.Boolean bool5 = _Animator11.GetBool(boolIsInNullA) //(Int32 id)

		if (bool5 == False)
            goto INSN_184A8DD5B
        endif

		if (this._ReadyToFeetPull == local13)
            goto INSN_184A8DD5B
        endif

		INSN_184A8DD5B:
		ulong local205 = 0

		System.Single deltaTime9 = UnityEngine.Time.deltaTime
		deltaTime9 = local204

		System.Single single14 = UnityEngine.Mathf.MoveTowards(deltaTime9, 1, deltaTime9) //(Single current, Single target, Single maxDelta)
		this._PullFeet = single14

		if (this._ReadyToFeetPull == local13)
            goto INSN_184A8DF12
        endif
		UnityEngine.Transform _Transform3 = this._Transform

		UnityEngine.Vector3 position5 = local205.position
		RootMotion.FinalIK.LimbIK leftLegIK = this.LeftLegIK
		System.Single single15 = position5.z
		RootMotion.FinalIK.IKSolverLimb solver7 = leftLegIK.solver
		System.Single single16 = position5.z
		solver7.IKPosition.z = single16
		RootMotion.FinalIK.LimbIK rightLegIK = this.RightLegIK
		RootMotion.FinalIK.IKSolverLimb solver8 = rightLegIK.solver
		solver8.IKPosition.z = single15
		RootMotion.FinalIK.LimbIK leftLegIK2 = this.LeftLegIK
		RootMotion.FinalIK.IKSolverLimb solver9 = leftLegIK2.solver
		UnityEngine.Animator _Animator12 = this._Animator
		System.Int32 floatTrueAbsoluteAngleToTarget = ProjectM.VampireSecondaryAnimationHandler.FloatTrueAbsoluteAngleToTarget

		System.Single float5 = _Animator12.GetFloat(floatTrueAbsoluteAngleToTarget) //(Int32 id)
		deltaTime9 = float5

		System.Single single17 = UnityEngine.Mathf.Lerp(local5, 1, deltaTime9) //(Single a, Single b, Single t)
		System.Single local226 = single17 * this.FeetPullStrength
		System.Single local227 = local226 * this._PullFeet
		solver9.IKPositionWeight = local227
		RootMotion.FinalIK.LimbIK rightLegIK2 = this.RightLegIK
		RootMotion.FinalIK.IKSolverLimb solver10 = rightLegIK2.solver
		UnityEngine.Animator _Animator13 = this._Animator
		System.Int32 floatTrueAbsoluteAngleToTarget2 = ProjectM.VampireSecondaryAnimationHandler.FloatTrueAbsoluteAngleToTarget

		System.Single float6 = _Animator13.GetFloat(floatTrueAbsoluteAngleToTarget2) //(Int32 id)
		deltaTime9 = float6

		System.Single single18 = UnityEngine.Mathf.Lerp(local5, 1, deltaTime9) //(Single a, Single b, Single t)
		System.Single local236 = single18 * this.FeetPullStrength
		System.Single local237 = local236 * this._PullFeet
		solver10.IKPositionWeight = local237

		INSN_184A8DF12:
		ProjectM.Hybrid.HybridModelAnimationComponent _HybridModelAnimationComponent2 = this._HybridModelAnimationComponent

		if (_HybridModelAnimationComponent2.LockDominantFootOnExit == local13)
            goto INSN_184A8E233
        endif

		if (this._LockFeetCallOneShot != local13)
            goto INSN_184A8E23A
        endif

		if (this._ReadyForLeftLock == local13)
            goto INSN_184A8E0B7
        endif
		RootMotion.FinalIK.LimbIK leftLegIK3 = this.LeftLegIK
		RootMotion.FinalIK.IKSolverLimb solver11 = leftLegIK3.solver
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = solver11.bone3
		UnityEngine.Transform transform3 = bone3.transform

		UnityEngine.Vector3 position6 = solver11.position
		UnityEngine.Transform _Transform4 = this._Transform
		System.Single single19 = position6.z

		UnityEngine.Vector3 position7 = solver11.position
		UnityEngine.Transform _Transform5 = this._Transform

		UnityEngine.Vector3 forward2 = solver11.forward

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Project()
		System.Single single20 = vector3.z

		System.Single magnitude = .magnitude
		ulong local260 = 0

		this.LockFeet(True, local260, True) //(Boolean lockLeft, Boolean lockRight, Boolean instant)
		this._LockFeetCallOneShot = True
		this._ReadyToFeetPull = local13
		this._LockTime = magnitude

		INSN_184A8E0B7:

		if (this._ReadyForRightLock == local13)
            goto INSN_184A8E23A
        endif
		RootMotion.FinalIK.LimbIK rightLegIK3 = this.RightLegIK
		RootMotion.FinalIK.IKSolverLimb solver12 = rightLegIK3.solver
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone32 = solver12.bone3
		UnityEngine.Transform transform4 = bone32.transform

		UnityEngine.Vector3 position8 = solver12.position
		System.Single single21 = position8.z

		UnityEngine.Transform transform5 = base.transform

		UnityEngine.Vector3 position9 = this.position
		UnityEngine.Transform _Transform6 = this._Transform

		UnityEngine.Vector3 forward3 = this.forward

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Project()
		System.Single single22 = vector32.z

		System.Single magnitude2 = .magnitude
		ulong local283 = 0
		magnitude = magnitude2

		this.LockFeet(local283, True, True) //(Boolean lockLeft, Boolean lockRight, Boolean instant)
		this._LockFeetCallOneShot = True
		this._ReadyToFeetPull = local13
		this._LockTime = magnitude

		INSN_184A8E233:
		this._LockFeetCallOneShot = local13

		INSN_184A8E23A:
		System.Single _LockTime = this._LockTime

		if (_LockTime <= -10)
            goto INSN_184A8E265
        endif
		this._LockLeftFoot = local13
		this._LockTime = -100

		INSN_184A8E265:

		if (_LockTime <= local5)
            goto INSN_184A8E27E
        endif
		ulong local285 = 0

		System.Single deltaTime10 = UnityEngine.Time.deltaTime
		this._LockTime = _LockTime

		INSN_184A8E27E:

		if (this._LockLeftFoot != local13)
            goto INSN_184A8E35D
        endif

		if (this._UnlockLeftFootInstant == local13)
            goto INSN_184A8E2DC
        endif
		RootMotion.FinalIK.LimbIK leftLegIK4 = this.LeftLegIK
		RootMotion.FinalIK.IKSolverLimb solver13 = leftLegIK4.solver
		solver13.IKPositionWeight = local13
		RootMotion.FinalIK.LimbIK leftLegIK5 = this.LeftLegIK
		RootMotion.FinalIK.IKSolverLimb solver14 = leftLegIK5.solver
		solver14.IKRotationWeight = local13
		this._UnlockLeftFootInstant = local13

		INSN_184A8E2DC:

		if (this._ReadyToFeetPull != local13)
            goto INSN_184A8E43A
        endif
		RootMotion.FinalIK.LimbIK leftLegIK6 = this.LeftLegIK
		RootMotion.FinalIK.IKSolverLimb solver15 = leftLegIK6.solver
		ulong local294 = 0

		System.Single deltaTime11 = UnityEngine.Time.deltaTime
		deltaTime11 = local293

		System.Single single23 = UnityEngine.Mathf.MoveTowards(deltaTime11, local5, deltaTime11) //(Single current, Single target, Single maxDelta)
		solver15.IKPositionWeight = single23
		RootMotion.FinalIK.LimbIK leftLegIK7 = this.LeftLegIK
		RootMotion.FinalIK.IKSolverLimb solver16 = leftLegIK7.solver
		ulong local301 = 0

		System.Single deltaTime12 = UnityEngine.Time.deltaTime

		INSN_184A8E35D:
		RootMotion.FinalIK.LimbIK leftLegIK8 = this.LeftLegIK

		if (this._LockLeftFootInstant == local13)
            goto INSN_184A8E3B4
        endif
		RootMotion.FinalIK.IKSolverLimb solver17 = leftLegIK8.solver
		solver17.IKPositionWeight = 1
		RootMotion.FinalIK.LimbIK leftLegIK9 = this.LeftLegIK
		RootMotion.FinalIK.IKSolverLimb solver18 = leftLegIK9.solver
		solver18.IKRotationWeight = 1
		this._LockLeftFootInstant = local13

		INSN_184A8E3B4:
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver18.OnPreUpdate



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void TransitionIKTranslationWeight(RootMotion.FinalIK.LimbIK legIK, System.Single goalWeight)
		RootMotion.FinalIK.IKSolverLimb solver = legIK.solver
		ulong local4 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		goalWeight = deltaTime
		deltaTime = local5

		System.Single single = UnityEngine.Mathf.MoveTowards(deltaTime, goalWeight, goalWeight) //(Single current, Single target, Single maxDelta)
		solver.IKPositionWeight = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void TransitionIKRotationWeight(RootMotion.FinalIK.LimbIK legIK, System.Single goalWeight)
		RootMotion.FinalIK.IKSolverLimb solver = legIK.solver
		ulong local4 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		goalWeight = deltaTime
		deltaTime = local5

		System.Single single = UnityEngine.Mathf.MoveTowards(deltaTime, goalWeight, goalWeight) //(Single current, Single target, Single maxDelta)
		solver.IKRotationWeight = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void SetIkTranslationWeight(RootMotion.FinalIK.LimbIK legIK, System.Single weight)
		RootMotion.FinalIK.IKSolverLimb solver = legIK.solver
		solver.IKPositionWeight = weight
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void SetIkRotationWeight(RootMotion.FinalIK.LimbIK legIK, System.Single weight)
		RootMotion.FinalIK.IKSolverLimb solver = legIK.solver
		solver.IKRotationWeight = weight
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void LockFeet(System.Boolean lockLeft, System.Boolean lockRight, System.Boolean instant)
		RootMotion.FinalIK.LimbIK leftLegIK = this.LeftLegIK
		RootMotion.FinalIK.IKSolverLimb solver = leftLegIK.solver
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = solver.bone3
		UnityEngine.Transform transform = bone3.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		solver.IKPosition.z = single
		RootMotion.FinalIK.LimbIK rightLegIK = this.RightLegIK
		RootMotion.FinalIK.IKSolverLimb solver2 = rightLegIK.solver
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone32 = solver2.bone3
		UnityEngine.Transform transform2 = bone32.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z
		solver2.IKPosition.z = single2
		RootMotion.FinalIK.LimbIK leftLegIK2 = this.LeftLegIK
		RootMotion.FinalIK.IKSolverLimb solver3 = leftLegIK2.solver
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone33 = solver3.bone3
		UnityEngine.Transform transform3 = bone33.transform

		UnityEngine.Quaternion rotation = .rotation
		solver3.IKRotation = constant19
		RootMotion.FinalIK.LimbIK rightLegIK2 = this.RightLegIK
		RootMotion.FinalIK.IKSolverLimb solver4 = rightLegIK2.solver
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone34 = solver4.bone3
		UnityEngine.Transform transform4 = bone34.transform

		UnityEngine.Quaternion rotation2 = .rotation
		solver4.IKRotation = constant26

		if (lockLeft != False)
		    this._LockLeftFoot = True

		    if (instant != False)
		        this._LockLeftFootInstant = True
		    endif
            

		    if (lockRight == False)
                goto INSN_184A8E8C9
            endif
		    this._LockRightFoot = True

		    if (instant == False)
                goto INSN_184A8E8C9
            endif
		    this._LockRightFootInstant = True

		    INSN_184A8E8C9:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void UnlockFeet(System.Boolean unlockLeft, System.Boolean unlockRight, System.Boolean instant)

		if (unlockLeft != False)
		    this._LockLeftFoot = False

		    if (instant != False)
		        this._UnlockLeftFootInstant = True
		    endif
            

		    if (unlockRight == False)
                goto INSN_184A8EA5F
            endif
		    this._LockRightFoot = False

		    if (instant == False)
                goto INSN_184A8EA5F
            endif
		    this._UnlockRightFootInstant = True

		    INSN_184A8EA5F:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void UpdateMountColliders(UnityEngine.CapsuleCollider[] CapsuleColliders)
		UnityEngine.CapsuleCollider[] _MountColliders = this._MountColliders

		if (_MountColliders != 0)
		    System.Int32 length = CapsuleColliders.Length
		    ulong local4 = 0

		    if (local4 < CapsuleColliders.Length)
		        UnityEngine.CapsuleCollider[] _MountColliders2 = this._MountColliders
		        UnityEngine.CapsuleCollider capsuleCollider = _MountColliders2[local4]

		        UnityEngine.Transform transform = capsuleCollider.transform
		        UnityEngine.CapsuleCollider capsuleCollider2 = CapsuleColliders[local4]

		        UnityEngine.Transform transform2 = capsuleCollider2.transform

		        UnityEngine.Vector3 position = .position
		        System.Single single = position.z

		        transform.set_position()
		        UnityEngine.CapsuleCollider[] _MountColliders3 = this._MountColliders
		        UnityEngine.CapsuleCollider capsuleCollider3 = _MountColliders3[local4]

		        UnityEngine.Transform transform3 = capsuleCollider3.transform
		        UnityEngine.CapsuleCollider capsuleCollider4 = CapsuleColliders[local4]

		        UnityEngine.Transform transform4 = capsuleCollider4.transform

		        UnityEngine.Quaternion rotation = .rotation

		        transform3.set_rotation()
		        UnityEngine.CapsuleCollider[] _MountColliders4 = this._MountColliders
		        UnityEngine.CapsuleCollider capsuleCollider5 = _MountColliders4[local4]

		        UnityEngine.Transform transform5 = capsuleCollider5.transform
		        UnityEngine.CapsuleCollider capsuleCollider6 = CapsuleColliders[local4]

		        UnityEngine.Transform transform6 = capsuleCollider6.transform

		        UnityEngine.Vector3 localScale = .localScale
		        System.Single single2 = localScale.z

		        transform5.set_localScale()
		        UnityEngine.CapsuleCollider[] _MountColliders5 = this._MountColliders
		        UnityEngine.CapsuleCollider capsuleCollider7 = _MountColliders5[local4]
		        UnityEngine.CapsuleCollider capsuleCollider8 = CapsuleColliders[local4]

		        System.Int32 direction = capsuleCollider8.direction

		        capsuleCollider7.direction = direction
		        UnityEngine.CapsuleCollider[] _MountColliders6 = this._MountColliders
		        UnityEngine.CapsuleCollider capsuleCollider9 = _MountColliders6[local4]
		        UnityEngine.CapsuleCollider capsuleCollider10 = CapsuleColliders[local4]

		        System.Single radius = capsuleCollider10.radius

		        capsuleCollider9.radius = radius
		        UnityEngine.CapsuleCollider[] _MountColliders7 = this._MountColliders
		        UnityEngine.CapsuleCollider capsuleCollider11 = _MountColliders7[local4]
		        UnityEngine.CapsuleCollider capsuleCollider12 = CapsuleColliders[local4]

		        System.Single height = capsuleCollider12.height
		        radius = height

		        capsuleCollider11.height = radius
		        UnityEngine.CapsuleCollider[] _MountColliders8 = this._MountColliders
		        UnityEngine.CapsuleCollider capsuleCollider13 = _MountColliders8[local4]
		        UnityEngine.CapsuleCollider capsuleCollider14 = CapsuleColliders[local4]

		        UnityEngine.Vector3 center = .center
		        System.Single single3 = center.z

		        capsuleCollider13.set_center()
		        local4 += 1
		    endif
            
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	System.Void .ctor()
		this.ProceduralMountSystemBlendInDuration = 0.1
		this.ProceduralMountSystemBlendOutDuration = 0.3
		this.FeetPullStrength = 0.5
		this.AngleDivider = 180
		this.CombatTransitionDuration = 0.1
		this.ForwardLockDuration = 0.21
		this.BackwardLockDuration = 0.1
		this.ForwardDiagonalLockDuration = 0.2
		this.BackwardDiagonalLockDuration = 0.2
		this.ForwardBlendOutDuration = 0.2
		this.BackwardBlendOutDuration = 0.1
		this.ForwardDiagonalBlendOutDuration = 0.2
		this.BackwardDiagonalBlendOutDuration = 0.1
		this._LockTime = -100

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireSecondaryAnimationHandler
	static System.Void .cctor()
		UnityEngine.Vector2[] local0 = new UnityEngine.Vector2[20]
		ulong local1 = 0
		local0[0] = 1065353216
		local0[0] = local1
		local0[1] = 3184315597
		local0[1] = 1065017672
		local0[2] = 1036831949
		local0[2] = 1065017672
		local0[3] = local1
		local0[3] = 3212836864
		local0[4] = 3184315597
		local0[4] = 3212501320
		local0[5] = 1036831949
		local0[5] = 3212501320
		local0[6] = 3212836864
		local0[6] = local1
		local0[7] = 3212165775
		local0[7] = 1048911544
		local0[8] = 3212165775
		local0[8] = 3196395192
		local0[9] = 1065353216
		local0[10] = 1064682127
		local0[10] = 1048911544
		local0[11] = 1064682127
		local0[11] = 3196395192
		local0[12] = 3209145876
		local0[12] = 1057971241
		local0[13] = 3205958205
		local0[13] = 1061158912
		local0[14] = 3209145876
		local0[14] = 3205454889
		local0[15] = 3205958205
		local0[15] = 3208642560
		local0[16] = 1061662228
		local0[16] = 1057971241
		local0[17] = 1058474557
		local0[17] = 1061158912
		local0[18] = 1061662228
		local0[18] = 3205454889
		local0[19] = 1058474557
		local0[19] = 3208642560
		ProjectM.VampireSecondaryAnimationHandler._PointArray = local0
		ProjectM.VampireSecondaryAnimationHandler.MaleRunStanceSet = constant62
		. = constant63
		. = constant64
		. = constant65
		. = constant56
		. = constant60
		. = constant55
		. = constant67

		System.Int32 int32 = UnityEngine.Animator.StringToHash("bool_isInNullA") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.BoolIsInNullA = int32

		System.Int32 int322 = UnityEngine.Animator.StringToHash("float_noZeroInstantInputX") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatNoZeroInstantInputX = int322

		System.Int32 int323 = UnityEngine.Animator.StringToHash("float_noZeroInstantInputY") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatNoZeroInstantInputY = int323

		System.Int32 int324 = UnityEngine.Animator.StringToHash("float_unarmedLocomotionCycleOffset") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatUnarmedLocomotionCycleOffset = int324

		System.Int32 int325 = UnityEngine.Animator.StringToHash("float_spearLocomotionCycleOffset") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatSpearLocomotionCycleOffset = int325

		System.Int32 int326 = UnityEngine.Animator.StringToHash("float_swordLocomotionCycleOffset") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatSwordLocomotionCycleOffset = int326

		System.Int32 int327 = UnityEngine.Animator.StringToHash("float_scytheLocomotionCycleOffset") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatScytheLocomotionCycleOffset = int327

		System.Int32 int328 = UnityEngine.Animator.StringToHash("float_crossbowLocomotionCycleOffset") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatCrossbowLocomotionCycleOffset = int328

		System.Int32 int329 = UnityEngine.Animator.StringToHash("float_maceLocomotionCycleOffset") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatMaceLocomotionCycleOffset = int329

		System.Int32 int3210 = UnityEngine.Animator.StringToHash("float_slasherLocomotionCycleOffset") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatSlasherLocomotionCycleOffset = int3210

		System.Int32 int3211 = UnityEngine.Animator.StringToHash("bool_mounting") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.BoolMounting = int3211

		System.Int32 int3212 = UnityEngine.Animator.StringToHash("bool_firingCrossbow") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.BoolFiringCrossbow = int3212

		System.Int32 int3213 = UnityEngine.Animator.StringToHash("float_velocity") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatVelocity = int3213

		System.Int32 int3214 = UnityEngine.Animator.StringToHash("float_softAngleToTarget") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatSoftAngleToTarget = int3214

		System.Int32 int3215 = UnityEngine.Animator.StringToHash("float_softAngleToMouse") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatSoftAngleToMouse = int3215

		System.Int32 int3216 = UnityEngine.Animator.StringToHash("float_angleToMouseDirection") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatAngleToMouseDirection = int3216

		System.Int32 int3217 = UnityEngine.Animator.StringToHash("float_chestTurnAngle") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatChestTurnAngle = int3217

		System.Int32 int3218 = UnityEngine.Animator.StringToHash("float_lookAngle") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatLookAngle = int3218

		System.Int32 int3219 = UnityEngine.Animator.StringToHash("float_headBendAngle") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatHeadBendAngle = int3219

		System.Int32 int3220 = UnityEngine.Animator.StringToHash("float_meleeTwistX") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatMeleeTwistX = int3220

		System.Int32 int3221 = UnityEngine.Animator.StringToHash("float_meleeTwistY") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatMeleeTwistY = int3221

		System.Int32 int3222 = UnityEngine.Animator.StringToHash("bool_isInCombat") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.BoolIsInCombat = int3222

		System.Int32 int3223 = UnityEngine.Animator.StringToHash("bool_isInNullAbility") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.BoolIsInNullAbility = int3223

		System.Int32 int3224 = UnityEngine.Animator.StringToHash("float_trueAbsoluteAngleToTarget") //(String name)
		ProjectM.VampireSecondaryAnimationHandler.FloatTrueAbsoluteAngleToTarget = int3224
		return
		throw new System.NullReferenceException()


