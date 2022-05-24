Type: QuadrupedSecondaryAnimationHandler


	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void Awake()

		UnityEngine.Transform transform = base.transform
		this._Transform = transform

		UnityEngine.Animator component = base.GetComponent<UnityEngine.Animator>()
		this._Animator = component
		UnityEngine.Transform _Transform = this._Transform

		UnityEngine.Vector3 position = .position
		UnityEngine.Transform _Transform2 = this._Transform
		System.Single single = position.z

		UnityEngine.Vector3 forward = .forward
		System.Single single2 = forward.z
		System.Int32 directionBufferSize = this.DirectionBufferSize
		this._AimTargetWorldPos.z = single
		UnityEngine.Vector3[] local13 = new UnityEngine.Vector3[directionBufferSize]
		this._DirectionBuffer = local13
		ulong local14 = 0

		if (this.DirectionBufferSize > local14)
		    UnityEngine.Transform _Transform3 = this._Transform
		    UnityEngine.Vector3[] _DirectionBuffer = this._DirectionBuffer

		    UnityEngine.Vector3 forward2 = .forward
		    local14 += 1
		    System.Int32 0 = 0
		    System.Single single3 = forward2.z
		    _DirectionBuffer[1] = single3
		endif
        

		if (local14 != this.DirectionBufferSize)
            goto INSN_184AEDC15
        endif
		this.FeetLockBlendDuration = 0.0001

		INSN_184AEDC15:
		RootMotion.FinalIK.LegIK[] local22 = new RootMotion.FinalIK.LegIK[4]
		RootMotion.FinalIK.LegIK leftFrontLegIK = this.LeftFrontLegIK

		if (leftFrontLegIK == 0)
            goto INSN_184AEDC53
        endif

		if (local22 == 0)
            goto INSN_184AEDD49
        endif

		INSN_184AEDC53:
		local22[0] = leftFrontLegIK
		RootMotion.FinalIK.LegIK rightFrontLegIK = this.RightFrontLegIK

		if (rightFrontLegIK == 0)
            goto INSN_184AEDC8D
        endif

		if (local22 == 0)
            goto INSN_184AEDD79
        endif

		INSN_184AEDC8D:
		local22[1] = rightFrontLegIK
		RootMotion.FinalIK.LegIK leftBackLegIK = this.LeftBackLegIK

		if (leftBackLegIK == 0)
            goto INSN_184AEDCC7
        endif

		if (local22 == 0)
            goto INSN_184AEDD99
        endif

		INSN_184AEDCC7:
		local22[2] = leftBackLegIK
		RootMotion.FinalIK.LegIK rightBackLegIK = this.RightBackLegIK

		if (rightBackLegIK == 0)
            goto INSN_184AEDD01
        endif

		if (local22 == 0)
            goto INSN_184AEDDB9
        endif

		INSN_184AEDD01:
		local22[3] = rightBackLegIK
		this._LegIKs = local22
		throw new System.NullReferenceException()

		INSN_184AEDD49:

		INSN_184AEDD79:

		INSN_184AEDD99:

		INSN_184AEDDB9:



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void Update()
		UnityEngine.Transform _Transform = this._Transform

		UnityEngine.Vector3 position = .position

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.ProjectOnPlane()
		UnityEngine.Transform _Transform2 = this._Transform

		UnityEngine.Vector3 forward = .forward

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.ProjectOnPlane()

		System.Single single = UnityEngine.Vector3.Angle()

		System.Single single2 = UnityEngine.Mathf.Clamp(single, -90, 90) //(Single value, Single min, Single max)
		UnityEngine.Transform _Transform3 = this._Transform

		UnityEngine.Vector3 right = .right

		UnityEngine.Vector3 up3 = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector33 = UnityEngine.Vector3.ProjectOnPlane()
		ulong local36 = 0
		  =  * .
		UnityEngine.Animator _Animator = this._Animator
		System.Int32 floatTurnFactor = ProjectM.QuadrupedSecondaryAnimationHandler.FloatTurnFactor

		System.Single float = _Animator.GetFloat(floatTurnFactor) //(Int32 id)
		System.Single _AimAngle = this._AimAngle
		ulong local42 = 0
		this._TurnFactor = float

		System.Single deltaTime = UnityEngine.Time.deltaTime
		System.Single local44 = deltaTime * 1000
		System.Single local46 = float * 80
		System.Single local47 = local44 * this.HeadAimSpeed
		local47 = _AimAngle

		System.Single single3 = UnityEngine.Mathf.MoveTowards(local47, single2, local47) //(Single current, Single target, Single maxDelta)
		UnityEngine.Animator _Animator2 = this._Animator
		this._AimAngle = single3
		local47 = single3
		System.Int32 floatHeadAimAngle = ProjectM.QuadrupedSecondaryAnimationHandler.FloatHeadAimAngle

		_Animator2.SetFloat(floatHeadAimAngle, local47) //(Int32 id, Single value)
		ulong local52 = 0

		if (this.IsMount != local52)
		    UnityEngine.Transform _Transform4 = this._Transform

		    UnityEngine.Vector3 forward2 = _Animator2.forward
		    System.Int32 directionBufferSize = this.DirectionBufferSize
		    System.Single single4 = forward2.z
		    System.Int32 local58 = directionBufferSize - 1

		    if (local58 > 0)
		        UnityEngine.Vector3[] _DirectionBuffer = this._DirectionBuffer
		        System.Int32 length = _DirectionBuffer.Length
		        System.Int32 1 = 1
		        System.Int32 0 = 0
		        local52 += 1
		        _DirectionBuffer[1] = 1
		        System.Int32 directionBufferSize2 = this.DirectionBufferSize
		        System.Int32 local62 = directionBufferSize2 - 1
		    endif
            
		    UnityEngine.Vector3[] _DirectionBuffer2 = this._DirectionBuffer
		    local58 = directionBufferSize
		    _DirectionBuffer2[1] = single4
		    UnityEngine.Vector3[] _DirectionBuffer3 = this._DirectionBuffer
		    UnityEngine.Vector3 local65 = _DirectionBuffer3[1]

		    System.Single single5 = UnityEngine.Vector3.Angle()
		    System.Single leanClampedAt = this.LeanClampedAt

		    System.Single single6 = UnityEngine.Mathf.Clamp(single5, local36, leanClampedAt) //(Single value, Single min, Single max)
		    single2 = single6

		    UnityEngine.Vector3 up4 = UnityEngine.Vector3.up
		    UnityEngine.Vector3[] _DirectionBuffer4 = this._DirectionBuffer
		    UnityEngine.Vector3 local74 = _DirectionBuffer4[1]

		    UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Cross(_DirectionBuffer4, up4) //(Vector3 lhs, Vector3 rhs)
		    single6 = leanClampedAt
		      = single6 * .

		    if ( >= local36)
                goto INSN_184AEEA7D
            endif

		    INSN_184AEEA7D:

		    UnityEngine.Vector3 up5 = UnityEngine.Vector3.up

		    UnityEngine.Vector3 vector35 = UnityEngine.Vector3.ProjectOnPlane()
		    single6 = leanClampedAt
		      = single6 * .

		    if ( <= local36)
                goto INSN_184AEEB17
            endif

		    INSN_184AEEB17:
		    ulong local86 = 0

		    System.Single deltaTime2 = UnityEngine.Time.deltaTime
		    _AimAngle = deltaTime2
		    System.Single local91 = deltaTime2 / 10

		    System.Single single7 = UnityEngine.Mathf.Clamp(local91, 0.25, 4) //(Single value, Single min, Single max)
		    System.Single local93 = _AimAngle * 30
		    System.Single _SoftAngleToTarget = this._SoftAngleToTarget

		    System.Single single8 = UnityEngine.Mathf.MoveTowards(_SoftAngleToTarget, 1, local93) //(Single current, Single target, Single maxDelta)
		    ulong local97 = 0
		    this._SoftAngleToTarget = single8

		    System.Single deltaTime3 = UnityEngine.Time.deltaTime
		    local93 = deltaTime3
		    System.Single local102 = deltaTime3 / 45

		    System.Single single9 = UnityEngine.Mathf.Clamp(local102, 1, 4) //(Single value, Single min, Single max)
		    System.Single local104 = local93 * 30

		    System.Single single10 = UnityEngine.Mathf.MoveTowards()
		    UnityEngine.Animator _Animator3 = this._Animator
		    this._SoftAngleToMouse = single10
		    System.Int32 floatAngleToMouseDirection = ProjectM.QuadrupedSecondaryAnimationHandler.FloatAngleToMouseDirection

		    _Animator3.SetFloatID()
		    UnityEngine.Animator _Animator4 = this._Animator
		    System.Int32 floatAngleToTargetDirection = ProjectM.QuadrupedSecondaryAnimationHandler.FloatAngleToTargetDirection

		    _Animator4.SetFloat(floatAngleToTargetDirection, 1) //(Int32 id, Single value)
		    UnityEngine.Animator _Animator5 = this._Animator
		    System.Single _SoftAngleToTarget2 = this._SoftAngleToTarget
		    System.Int32 floatSoftAngleToTarget = ProjectM.QuadrupedSecondaryAnimationHandler.FloatSoftAngleToTarget

		    _Animator5.SetFloat(floatSoftAngleToTarget, _SoftAngleToTarget2) //(Int32 id, Single value)
		    UnityEngine.Animator _Animator6 = this._Animator
		    System.Single _SoftAngleToMouse = this._SoftAngleToMouse
		    System.Int32 floatSoftAngleToMouse = ProjectM.QuadrupedSecondaryAnimationHandler.FloatSoftAngleToMouse

		    _Animator6.SetFloat(floatSoftAngleToMouse, _SoftAngleToMouse) //(Int32 id, Single value)
		    UnityEngine.Animator _Animator7 = this._Animator
		      =  * .
		      =  * .
		      =  * .
		    System.Int32 floatVelocityDirection = ProjectM.QuadrupedSecondaryAnimationHandler.FloatVelocityDirection

		    _Animator7.SetFloat(floatVelocityDirection, _SoftAngleToMouse) //(Int32 id, Single value)
		endif
        

		if (this.LockFeetInIdle == local52)
            goto INSN_184AEEEB6
        endif
		UnityEngine.Animator _Animator8 = this._Animator
		System.Int32 floatVelocity = ProjectM.QuadrupedSecondaryAnimationHandler.FloatVelocity

		System.Single float2 = _Animator8.GetFloat(floatVelocity) //(Int32 id)

		if (this._FeetLockCallOneShot != local52)
            goto INSN_184AEEDF4
        endif
		UnityEngine.Animator _Animator9 = this._Animator
		System.Int32 boolFreeFeet = ProjectM.QuadrupedSecondaryAnimationHandler.BoolFreeFeet

		System.Boolean bool = _Animator9.GetBool(boolFreeFeet) //(Int32 id)

		if (bool != False)
            goto INSN_184AEEDF4
        endif
		ulong local137 = 0

		this.LockFeet(local137) //(Boolean instant)
		this._FeetLockCallOneShot = True

		INSN_184AEEDF4:
		UnityEngine.Animator _Animator10 = this._Animator
		System.Int32 floatVelocity2 = ProjectM.QuadrupedSecondaryAnimationHandler.FloatVelocity

		System.Single float3 = _Animator10.GetFloat(floatVelocity2) //(Int32 id)

		if (float3 <= 0.009999999776482582)
            goto INSN_184AEEE52
        endif

		if (this._FeetLockCallOneShot == local52)
            goto INSN_184AEEE52
        endif
		this._FeetLockCallOneShot = local52

		INSN_184AEEE52:
		UnityEngine.Animator _Animator11 = this._Animator
		System.Int32 boolFreeFeet2 = ProjectM.QuadrupedSecondaryAnimationHandler.BoolFreeFeet

		System.Boolean bool2 = _Animator11.GetBool(boolFreeFeet2) //(Int32 id)

		if (bool2 == False)
            goto INSN_184AEEEB6
        endif

		if (this._FeetLockCallOneShot == local52)
            goto INSN_184AEEEB6
        endif
		this._UnlockInstant = True
		this._LockFeet = local52

		INSN_184AEEEB6:
		System.Boolean lockTranslation = this.LockTranslation

		if (this._LockFeet != local52)
            goto INSN_184AEF002
        endif

		if (this._UnlockInstant == local52)
            goto INSN_184AEEF73
        endif

		if (lockTranslation == False)
            goto INSN_184AEEF1E
        endif
		RootMotion.FinalIK.LegIK[] _LegIKs = this._LegIKs
		System.Int32 length2 = _LegIKs.Length

		if (local52 >= length2)
            goto INSN_184AEEF1E
        endif
		RootMotion.FinalIK.LegIK legIK = _LegIKs[local52]
		RootMotion.FinalIK.IKSolverLeg solver = legIK.solver
		local52 += 1
		solver.IKPositionWeight = local52

		INSN_184AEEF1E:

		if (this.LockRotation == local52)
            goto INSN_184AEEF6B
        endif
		RootMotion.FinalIK.LegIK[] _LegIKs2 = this._LegIKs
		System.Int32 length3 = _LegIKs2.Length

		if (local52 >= length3)
            goto INSN_184AEEF6B
        endif
		RootMotion.FinalIK.LegIK legIK2 = _LegIKs2[local52]
		RootMotion.FinalIK.IKSolverLeg solver2 = legIK2.solver
		local52 += 1
		solver2.IKRotationWeight = local52

		INSN_184AEEF6B:
		this._UnlockInstant = local52

		INSN_184AEEF73:

		if (solver2 == 0)
            goto INSN_184AEEF85
        endif
		ulong local156 = 0

		this.TransitionIKTranslationWeight(local156) //(Single goalWeight)

		INSN_184AEEF85:

		if (this.LockRotation == local52)
            goto INSN_184AEEF98
        endif
		ulong local157 = 0
		ulong local158 = 0

		this.TransitionIKRotationWeight(local158) //(Single goalWeight)

		INSN_184AEEF98:
		return

		INSN_184AEF002:

		if (solver2 == 0)
            goto INSN_184AEF05E
        endif
		  = local157.

		if (constant104 >= solver2)
            goto INSN_184AEF05E
        endif
		 += 1
		. = 1065353216

		INSN_184AEF05E:

		if (constant104 >= constant104)
            goto INSN_184AEF0A2
        endif
		 += 1
		. = 1065353216

		INSN_184AEF0A2:
		. = 0

		if (constant104 == 0)
            goto INSN_184AEF0C1
        endif

		.TransitionIKTranslationWeight()

		INSN_184AEF0C1:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void LateUpdate()
		ulong local1 = 0

		if (this.IsMount != local1)
		    UnityEngine.Transform _Transform = this._Transform

		    UnityEngine.Quaternion localRotation = this.localRotation

		    UnityEngine.Vector3 eulerAngles = .eulerAngles
		    System.Single single = eulerAngles.z

		    UnityEngine.Transform transform = base.transform
		    System.Single turnLeanFactor = this.TurnLeanFactor
		    ulong local13 = 0

		    System.Single magnitude = .magnitude
		    System.Single local16 = turnLeanFactor * -1
		    System.Single local17 = local16 / 10

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(magnitude, local13, magnitude) //(Single x, Single y, Single z)

		    transform.set_localRotation()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	static System.Single GetPosNeg(UnityEngine.Vector3 right, UnityEngine.Vector3 aim)

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z
		System.Single single2 = right.z

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.ProjectOnPlane()
		System.Single single3 = aim.z
		System.Single single4 = vector3.z
		  = single3 * .
		ulong local10 = 0

		if ( > local10)
		    return constant5
		endif
        
		return constant7



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void TransitionIKTranslationWeight(System.Single goalWeight)
		RootMotion.FinalIK.LegIK[] _LegIKs = this._LegIKs
		ulong local3 = 0
		System.Int32 length = _LegIKs.Length

		if (local3 < length)
		    RootMotion.FinalIK.LegIK legIK = _LegIKs[local3]
		    RootMotion.FinalIK.IKSolverLeg solver = legIK.solver
		    ulong local8 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		    deltaTime = local7

		    System.Single single = UnityEngine.Mathf.MoveTowards(deltaTime, goalWeight, deltaTime) //(Single current, Single target, Single maxDelta)
		    local3 += 1
		    solver.IKPositionWeight = single
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void TransitionIKRotationWeight(System.Single goalWeight)
		RootMotion.FinalIK.LegIK[] _LegIKs = this._LegIKs
		ulong local3 = 0
		System.Int32 length = _LegIKs.Length

		if (local3 < length)
		    RootMotion.FinalIK.LegIK legIK = _LegIKs[local3]
		    RootMotion.FinalIK.IKSolverLeg solver = legIK.solver
		    ulong local8 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		    deltaTime = local7

		    System.Single single = UnityEngine.Mathf.MoveTowards(deltaTime, goalWeight, deltaTime) //(Single current, Single target, Single maxDelta)
		    local3 += 1
		    solver.IKRotationWeight = single
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void SetIkTranslationWeight(System.Single weight)
		RootMotion.FinalIK.LegIK[] _LegIKs = this._LegIKs
		ulong local3 = 0
		System.Int32 length = _LegIKs.Length

		if (local3 < length)
		    RootMotion.FinalIK.LegIK legIK = _LegIKs[local3]
		    RootMotion.FinalIK.IKSolverLeg solver = legIK.solver
		    local3 += 1
		    solver.IKPositionWeight = weight
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void SetIkRotationWeight(System.Single weight)
		RootMotion.FinalIK.LegIK[] _LegIKs = this._LegIKs
		ulong local3 = 0
		System.Int32 length = _LegIKs.Length

		if (local3 < length)
		    RootMotion.FinalIK.LegIK legIK = _LegIKs[local3]
		    RootMotion.FinalIK.IKSolverLeg solver = legIK.solver
		    local3 += 1
		    solver.IKRotationWeight = weight
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void SetAimTarget(UnityEngine.Vector3 worldPos)
		System.Single single = worldPos.z
		this._AimTargetWorldPos.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void LockFeet(System.Boolean instant)
		RootMotion.FinalIK.LegIK leftFrontLegIK = this.LeftFrontLegIK
		RootMotion.FinalIK.IKSolverLeg solver = leftFrontLegIK.solver
		RootMotion.FinalIK.IKSolver/Point point = solver.toe
		UnityEngine.Transform transform = point.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		solver.IKPosition.z = single
		RootMotion.FinalIK.LegIK rightFrontLegIK = this.RightFrontLegIK
		RootMotion.FinalIK.IKSolverLeg solver2 = rightFrontLegIK.solver
		RootMotion.FinalIK.IKSolver/Point point2 = solver2.toe
		UnityEngine.Transform transform2 = point2.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z
		solver2.IKPosition.z = single2
		RootMotion.FinalIK.LegIK leftBackLegIK = this.LeftBackLegIK
		RootMotion.FinalIK.IKSolverLeg solver3 = leftBackLegIK.solver
		RootMotion.FinalIK.IKSolver/Point point3 = solver3.toe
		UnityEngine.Transform transform3 = point3.transform

		UnityEngine.Vector3 position3 = .position
		System.Single single3 = position3.z
		solver3.IKPosition.z = single3
		RootMotion.FinalIK.LegIK rightBackLegIK = this.RightBackLegIK
		RootMotion.FinalIK.IKSolverLeg solver4 = rightBackLegIK.solver
		RootMotion.FinalIK.IKSolver/Point point4 = solver4.toe
		UnityEngine.Transform transform4 = point4.transform

		UnityEngine.Vector3 position4 = .position
		System.Single single4 = position4.z
		solver4.IKPosition.z = single4
		RootMotion.FinalIK.LegIK leftFrontLegIK2 = this.LeftFrontLegIK
		RootMotion.FinalIK.IKSolverLeg solver5 = leftFrontLegIK2.solver
		RootMotion.FinalIK.IKSolver/Point point5 = solver5.toe
		UnityEngine.Transform transform5 = point5.transform

		UnityEngine.Quaternion rotation = .rotation
		solver5.IKRotation = constant31
		RootMotion.FinalIK.LegIK rightFrontLegIK2 = this.RightFrontLegIK
		RootMotion.FinalIK.IKSolverLeg solver6 = rightFrontLegIK2.solver
		RootMotion.FinalIK.IKSolver/Point point6 = solver6.toe
		UnityEngine.Transform transform6 = point6.transform

		UnityEngine.Quaternion rotation2 = .rotation
		solver6.IKRotation = constant38
		RootMotion.FinalIK.LegIK leftBackLegIK2 = this.LeftBackLegIK
		RootMotion.FinalIK.IKSolverLeg solver7 = leftBackLegIK2.solver
		RootMotion.FinalIK.IKSolver/Point point7 = solver7.toe
		UnityEngine.Transform transform7 = point7.transform

		UnityEngine.Quaternion rotation3 = .rotation
		solver7.IKRotation = constant45
		RootMotion.FinalIK.LegIK rightBackLegIK2 = this.RightBackLegIK
		RootMotion.FinalIK.IKSolverLeg solver8 = rightBackLegIK2.solver
		RootMotion.FinalIK.IKSolver/Point point8 = solver8.toe
		UnityEngine.Transform transform8 = point8.transform

		UnityEngine.Quaternion rotation4 = .rotation
		solver8.IKRotation = constant52
		this._LockFeet = True

		if (instant != False)
		    this._LockInstant = True
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void UnlockFeet(System.Boolean instant)
		this._LockFeet = False

		if (instant != False)
		    this._UnlockInstant = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void FeedMounterData(UnityEngine.Vector3 velocity, System.Single angleToMouse)
		System.Single single = velocity.z
		this._InternalMounterData.Velocity.z = single
		this._InternalMounterData = angleToMouse
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	System.Void .ctor()
		this.SoftAdditiveTurnSpeed = 7
		this.SoftIdleTurnSpeed = 7
		this.DirectionBufferSize = 3
		this.TurnLeanFactor = 1
		this.LeanClampedAt = 4
		this.LockFeetInIdle = True
		this.LockTranslation = True
		this.HeadAimSpeed = 1

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.QuadrupedSecondaryAnimationHandler
	static System.Void .cctor()

		System.Int32 int32 = UnityEngine.Animator.StringToHash("float_turnFactor") //(String name)
		ProjectM.QuadrupedSecondaryAnimationHandler.FloatTurnFactor = int32

		System.Int32 int322 = UnityEngine.Animator.StringToHash("float_headAimAngle") //(String name)
		ProjectM.QuadrupedSecondaryAnimationHandler.FloatHeadAimAngle = int322

		System.Int32 int323 = UnityEngine.Animator.StringToHash("float_angleToMouseDirection") //(String name)
		ProjectM.QuadrupedSecondaryAnimationHandler.FloatAngleToMouseDirection = int323

		System.Int32 int324 = UnityEngine.Animator.StringToHash("float_angleToTargetDirection") //(String name)
		ProjectM.QuadrupedSecondaryAnimationHandler.FloatAngleToTargetDirection = int324

		System.Int32 int325 = UnityEngine.Animator.StringToHash("float_softAngleToTarget") //(String name)
		ProjectM.QuadrupedSecondaryAnimationHandler.FloatSoftAngleToTarget = int325

		System.Int32 int326 = UnityEngine.Animator.StringToHash("float_softAngleToMouse") //(String name)
		ProjectM.QuadrupedSecondaryAnimationHandler.FloatSoftAngleToMouse = int326

		System.Int32 int327 = UnityEngine.Animator.StringToHash("float_velocityDirection") //(String name)
		ProjectM.QuadrupedSecondaryAnimationHandler.FloatVelocityDirection = int327

		System.Int32 int328 = UnityEngine.Animator.StringToHash("float_velocity") //(String name)
		ProjectM.QuadrupedSecondaryAnimationHandler.FloatVelocity = int328

		System.Int32 int329 = UnityEngine.Animator.StringToHash("bool_freeFeet") //(String name)
		ProjectM.QuadrupedSecondaryAnimationHandler.BoolFreeFeet = int329
		return


