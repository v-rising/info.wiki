Type: PetView


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void Awake()
		UnityEngine.Transform transformToMove = this.TransformToMove
		ulong local2 = 0

		UnityEngine.Animator component = transformToMove.GetComponent<UnityEngine.Animator>()
		this.Animator = component
		UnityEngine.Transform transformToMove2 = this.TransformToMove

		RootMotion.FinalIK.AimIK component2 = transformToMove2.GetComponent<RootMotion.FinalIK.AimIK>()
		this._AimIK = component2
		RootMotion.FinalIK.AimIK _AimIK = this._AimIK
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_AimIK, local8) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.AimIK _AimIK2 = this._AimIK
		    RootMotion.FinalIK.IKSolverAim solver = _AimIK2.solver
		    UnityEngine.Transform target = solver.target
		    this._AimIKTarget = target
		endif
        
		this._LookAtInIdleTime = local2
		this._LookAtBlendFactorStrength = local2

		if (solver != 0)
            goto INSN_184A441E1
        endif
		this.LookAtBlendInDuration = 1E-05

		INSN_184A441E1:

		if (solver != 0)
            goto INSN_184A441FA
        endif
		this.LookAtBlendInDuration = 1E-05

		INSN_184A441FA:
		UnityEngine.Transform transformToMove3 = this.TransformToMove

		UnityEngine.Vector3 localScale = .localScale
		System.Single single = localScale.z
		this._OriginalLocalScale.z = single
		System.String[] local20 = new System.String[1]

		if ("StaticMapCollision" == 0)
            goto INSN_184A44271
        endif

		if (local20 == 0)
            goto INSN_184A4463D
        endif

		INSN_184A44271:
		local20[0] = "StaticMapCollision"

		System.Int32 mask = UnityEngine.LayerMask.GetMask(local20) //(String[] layerNames)
		this._CollisionLayerMask = mask
		System.Single movementSpeed = this.MovementSpeed
		this._OriginalMovementSpeed = movementSpeed

		if (this.IsFlying != local2)
            goto INSN_184A4432B
        endif

		UnityEngine.Vector3 normalized = .normalized
		System.Single single2 = normalized.z
		single2 = local15

		INSN_184A4432B:

		UnityEngine.Vector3 normalized2 = .normalized
		System.Single single3 = normalized2.z
		this._GoalPosition.z = single3

		UnityEngine.Transform transform = base.transform
		System.Single single4 = this._GoalPosition.z

		transform.set_position()
		System.Single speedIncreaseDistanceTreshold = this.SpeedIncreaseDistanceTreshold
		this._SpeedIncreaseDistanceTreshold = speedIncreaseDistanceTreshold

		if (this.IsFlying == local2)
            goto INSN_184A44476
        endif
		System.Single baseGoalPositionRotationSpeed = this.BaseGoalPositionRotationSpeed
		this._BaseGoalPositionRotationSpeed = baseGoalPositionRotationSpeed
		this._IsPetFlying = True

		System.Single single5 = UnityEngine.Random.Range()
		this._MovingHeightMaxVariation = single5

		System.Single single6 = UnityEngine.Random.Range()
		System.Single movingHeightRandomCallDelay = this.MovingHeightRandomCallDelay
		this._MovingHeightRandomCallTimer = movingHeightRandomCallDelay
		this._MovingHeightVariationFrequency = single6

		INSN_184A44476:
		UnityEngine.GameObject showEffect = this.ShowEffect
		ulong local51 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(showEffect, local51) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_184A44554
        endif
		UnityEngine.GameObject showEffect2 = this.ShowEffect

		UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(showEffect2) //(T original)
		this._ShowEffectInstance = gameObject
		UnityEngine.GameObject _ShowEffectInstance = this._ShowEffectInstance

		UnityEngine.ParticleSystem component3 = _ShowEffectInstance.GetComponent<UnityEngine.ParticleSystem>()

		UnityEngine.ParticleSystem/MainModule main = component3.main

		UnityEngine.ParticleSystem/MainModule.set_playOnAwake_Injected(main, True) //(MainModule& _unity_self, Boolean value)
		UnityEngine.GameObject _ShowEffectInstance2 = this._ShowEffectInstance
		ulong local62 = 0

		_ShowEffectInstance2.SetActive(local62) //(Boolean value)
		UnityEngine.GameObject _ShowEffectInstance3 = this._ShowEffectInstance

		UnityEngine.Object.DontDestroyOnLoad(_ShowEffectInstance3) //(Object target)

		INSN_184A44554:
		UnityEngine.GameObject hideEffect = this.HideEffect
		ulong local67 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(hideEffect, local67) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_184A44626
        endif
		UnityEngine.GameObject hideEffect2 = this.HideEffect

		UnityEngine.GameObject gameObject2 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(hideEffect2) //(T original)
		this._HideEffectInstance = gameObject2
		UnityEngine.GameObject _HideEffectInstance = this._HideEffectInstance

		UnityEngine.ParticleSystem component4 = _HideEffectInstance.GetComponent<UnityEngine.ParticleSystem>()

		UnityEngine.ParticleSystem/MainModule main2 = component4.main

		UnityEngine.ParticleSystem/MainModule.set_playOnAwake_Injected(main2, True) //(MainModule& _unity_self, Boolean value)
		UnityEngine.GameObject _HideEffectInstance2 = this._HideEffectInstance
		ulong local78 = 0

		_HideEffectInstance2.SetActive(local78) //(Boolean value)
		UnityEngine.GameObject _HideEffectInstance3 = this._HideEffectInstance

		UnityEngine.Object.DontDestroyOnLoad(_HideEffectInstance3) //(Object target)

		INSN_184A44626:
		return
		throw new System.NullReferenceException()

		INSN_184A4463D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void OnDestroy()
		UnityEngine.GameObject _ShowEffectInstance = this._ShowEffectInstance
		this._HasSetAnimationStartTime = False
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ShowEffectInstance, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject _ShowEffectInstance2 = this._ShowEffectInstance

		    UnityEngine.Object.Destroy(_ShowEffectInstance2) //(Object obj)
		endif
        
		UnityEngine.GameObject _HideEffectInstance = this._HideEffectInstance
		ulong local9 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_HideEffectInstance, local9) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_184A4575E
        endif
		UnityEngine.GameObject _HideEffectInstance2 = this._HideEffectInstance

		UnityEngine.Object.Destroy(_HideEffectInstance2) //(Object obj)

		INSN_184A4575E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void OnEnable()
		this._HasSetAnimationStartTime = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void OnDisable()
		UnityEngine.GameObject _ShowEffectInstance = this._ShowEffectInstance
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ShowEffectInstance, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject _ShowEffectInstance2 = this._ShowEffectInstance

		    System.Boolean activeSelf = _ShowEffectInstance2.activeSelf

		    if (activeSelf != False)
		        UnityEngine.GameObject _ShowEffectInstance3 = this._ShowEffectInstance
		        ulong local10 = 0

		        _ShowEffectInstance3.SetActive(local10) //(Boolean value)
		    endif
            
		    UnityEngine.GameObject _HideEffectInstance = this._HideEffectInstance
		    ulong local13 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_HideEffectInstance, local13) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_184A45851
            endif
		    UnityEngine.GameObject _HideEffectInstance2 = this._HideEffectInstance

		    System.Boolean activeSelf2 = _HideEffectInstance2.activeSelf

		    if (activeSelf2 == False)
                goto INSN_184A45851
            endif
		    UnityEngine.GameObject _HideEffectInstance3 = this._HideEffectInstance
		    ulong local20 = 0

		    _HideEffectInstance3.SetActive(local20) //(Boolean value)

		    INSN_184A45851:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void UpdatePet(ProjectM.Hybrid.PetViewData& data, System.Single startAnimationTime)

		UnityEngine.GameObject gameObject = base.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != False)

		    if (this._HasSetAnimationStartTime == False)
		        this._HasSetAnimationStartTime = True
		    endif
            

		    if (data.Visible != False)
                goto INSN_184A46BC4
            endif

		    if (this._IsMovedAway != False)
                goto INSN_184A46B12
            endif

		    if (this._EnabledThisFrame != False)
                goto INSN_184A46B12
            endif
		    System.Single single = this._LastPosition.z

		    this.PlayHideEffect()

		    INSN_184A46B12:
		    UnityEngine.Transform transformToMove = this.TransformToMove

		    UnityEngine.Vector3 position = .position
		    System.Single single2 = position.z

		    System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		    if (boolean == False)
                goto INSN_184A46BBD
            endif
		    UnityEngine.Transform transformToMove2 = this.TransformToMove

		    transformToMove2.set_position()

		    INSN_184A46BBD:

		    INSN_184A46BC4:
		      = data.
		    this.GameplayCharacterPos.z = 1
		    System.Single single3 = data.Direction.z
		    this.GameplayCharacterForward.z = single3
		    UnityEngine.Vector3 direction = data.Direction
		    this.GameplayFlyingPetBaseHeight = 1.523672
		    this.GameplayCharacterRight.z = direction
		    System.Single groundHeight = data.GroundHeight
		    this.GameplayGroundHeight = groundHeight
		    System.Boolean enableGroundDetection = data.EnableGroundDetection
		    this.GameplayEnableGroundDetection = enableGroundDetection
		    System.Boolean _IsMovedAway = this._IsMovedAway
		    this.GameplayUseAbsoluteTransformation = _IsMovedAway

		    this.UpdatePetInternal()
		    ulong local29 = 0
		    this._IsMovedAway = local29

		    UnityEngine.GameObject gameObject2 = base.gameObject

		    System.Boolean activeSelf2 = gameObject2.activeSelf

		    if (activeSelf2 != False)
                goto INSN_184A46C93
            endif

		    UnityEngine.GameObject gameObject3 = base.gameObject

		    gameObject3.SetActive(True) //(Boolean value)

		    INSN_184A46C93:
		    this._EnabledThisFrame = False
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void UpdatePet(ProjectM.Hybrid.PetViewData& data)

		if (data.Visible == False)

		    if (this._IsMovedAway == False)

		        if (this._EnabledThisFrame == False)
		            System.Single single = this._LastPosition.z

		            this.PlayHideEffect()
		        endif
                
		        UnityEngine.Transform transformToMove = this.TransformToMove

		        UnityEngine.Vector3 position = .position
		        System.Single single2 = position.z

		        System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		        if (boolean == False)
                    goto INSN_184A46DA5
                endif
		        UnityEngine.Transform transformToMove2 = this.TransformToMove

		        transformToMove2.set_position()

		        INSN_184A46DA5:
		    else
		          = data.
		        this.GameplayCharacterPos.z = 
		        System.Single single3 = data.Direction.z
		        this.GameplayCharacterForward.z = single3
		        UnityEngine.Vector3 direction = data.Direction
		        this.GameplayFlyingPetBaseHeight = 1.523672
		        this.GameplayCharacterRight.z = direction
		        System.Single groundHeight = data.GroundHeight
		        this.GameplayGroundHeight = groundHeight
		        System.Boolean enableGroundDetection = data.EnableGroundDetection
		        this.GameplayEnableGroundDetection = enableGroundDetection
		        System.Boolean _IsMovedAway = this._IsMovedAway
		        this.GameplayUseAbsoluteTransformation = _IsMovedAway

		        this.UpdatePetInternal()
		        ulong local24 = 0
		    endif
            
		    this._IsMovedAway = local24

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.Boolean activeSelf = gameObject.activeSelf

		    if (activeSelf != False)
                goto INSN_184A46E78
            endif

		    UnityEngine.GameObject gameObject2 = base.gameObject

		    gameObject2.SetActive(True) //(Boolean value)

		    INSN_184A46E78:
		    this._EnabledThisFrame = False
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void MoveAway()
		UnityEngine.Transform transformToMove = this.TransformToMove

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		if (boolean != False)
		    UnityEngine.Transform transformToMove2 = this.TransformToMove

		    transformToMove2.set_position()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void UpdatePetInternal()
		ulong local1 = 0
		ulong local2 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime

		System.Single single = UnityEngine.Mathf.Max(deltaTime, 9.999999747378752E-06) //(Single a, Single b)
		RootMotion.FinalIK.AimIK _AimIK = this._AimIK
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_AimIK, local8) //(Object x, Object y)
		ulong local10 = 0

		if (boolean != False)
		    UnityEngine.AnimationCurve lookAtCurve = this.LookAtCurve
		    System.Single _LookAtInIdleTime = this._LookAtInIdleTime

		    System.Single single2 = lookAtCurve.Evaluate(_LookAtInIdleTime) //(Single time)
		    System.Single gameplayFlyingPetBaseHeight = this.GameplayFlyingPetBaseHeight
		    System.Single local16 = gameplayFlyingPetBaseHeight * 0.5
		    System.Single single3 = this.GameplayCharacterPos.z
		    UnityEngine.Transform _AimIKTarget = this._AimIKTarget
		    this._SampledLookAtStrength = single2

		    _AimIKTarget.set_position()
		    ulong local21 = 0

		    System.Single deltaTime2 = UnityEngine.Time.deltaTime

		    if (_AimIKTarget == 0)
		    else
		        local16 = deltaTime2
		        deltaTime2 = local22
		    endif
            

		    System.Single single4 = UnityEngine.Mathf.Clamp01(deltaTime2) //(Single value)
		    this._LookAtBlendFactorStrength = single4
		    RootMotion.FinalIK.AimIK _AimIK2 = this._AimIK
		    RootMotion.FinalIK.IKSolverAim solver = _AimIK2.solver
		    System.Single _SampledLookAtStrength = this._SampledLookAtStrength
		    System.Single local29 = _SampledLookAtStrength * this._LookAtBlendFactorStrength
		    solver.IKPositionWeight = local29
		endif
        
		System.Single single5 = this.GameplayCharacterPos.z
		System.Single single6 = this._LastCharacerPos.z

		System.Single magnitude = _AimIK.magnitude
		this._CharacterVelocity = magnitude

		if (this._Show != False)
            goto INSN_184A45CD6
        endif

		if (this._Hide == False)
            goto INSN_184A45E11
        endif

		if (this._InitTeleport == False)
            goto INSN_184A45E11
        endif
		System.Single single7 = this.ShrinkSize.z
		System.Single _ScaleLerpFactor = this._ScaleLerpFactor
		UnityEngine.Transform transformToMove = this.TransformToMove

		System.Single single8 = UnityEngine.Mathf.Clamp01(_ScaleLerpFactor) //(Single value)

		transformToMove.set_localScale()
		System.Single _ScaleLerpFactor2 = this._ScaleLerpFactor
		this._ScaleLerpFactor = single

		INSN_184A45CD6:
		System.Single single9 = this._OriginalLocalScale.z
		System.Single _ScaleLerpFactor3 = this._ScaleLerpFactor
		UnityEngine.Transform transformToMove2 = this.TransformToMove
		this._Hide = False

		System.Single single10 = UnityEngine.Mathf.Clamp01(_ScaleLerpFactor3) //(Single value)

		transformToMove2.set_localScale()
		UnityEngine.Transform transformToMove3 = this.TransformToMove
		single10 = single
		this._ScaleLerpFactor = single10

		UnityEngine.Vector3 localScale = .localScale
		System.Single single11 = this._OriginalLocalScale.z
		System.Single single12 = localScale.z

		System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		if (boolean2 == False)
            goto INSN_184A45E11
        endif
		this._Show = False

		INSN_184A45E11:
		UnityEngine.Transform transformToMove4 = this.TransformToMove

		UnityEngine.Vector3 position = .position
		UnityEngine.Transform transformToMove5 = this.TransformToMove
		System.Single single13 = position.z

		UnityEngine.Vector3 forward = .forward
		ulong local63 = 0

		if (this._IsPetFlying != local63)
            goto INSN_184A45EB4
        endif
		System.Single single14 = this.GameplayCharacterPos.z

		INSN_184A45EB4:
		System.Single gameplayFlyingPetBaseHeight2 = this.GameplayFlyingPetBaseHeight
		ulong local70 = 0
		this._MinHeightThresholdModifier = local70

		if (this.AbsoluteGoalTarget == local63)
            goto INSN_184A45F34
        endif
		System.Single single15 = this.GameplayCharacterPos.z

		INSN_184A45F34:
		ulong local75 = 0
		System.Single _MinHeightThresholdModifier = this._MinHeightThresholdModifier

		System.Single time = UnityEngine.Time.time
		System.Single _BaseRotation = this._BaseRotation
		ulong local82 = 0

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(time, local82, _BaseRotation) //(Single x, Single y, Single z)

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single16 = right.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single17 = vector3.z
		time = local79
		_BaseRotation = time
		this._GoalPosition.z = single17

		UnityEngine.Vector3 vector32 = .AdjustForStaticCollision()
		System.Single single18 = vector32.z
		_BaseRotation = single17
		this._GoalPosition.z = single18
		System.Single single19 = this._LastPosition.z
		System.Single single20 = this.GameplayCharacterPos.z

		if (this._IsPetFlying == local63)
            goto INSN_184A4619A
        endif
		System.Single single21 = this.GameplayCharacterPos.z
		single17 = single20
		System.Single single22 = this._LastPosition.z
		_BaseRotation = single20
		single20 = single17
		single20 = single17

		INSN_184A4619A:

		UnityEngine.Vector3 normalized = .normalized
		System.Single single23 = normalized.z

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single24 = up.z

		UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Cross()
		System.Single single25 = this._LastPosition.z

		if (this._IsPetFlying != local63)
            goto INSN_184A46256
        endif

		INSN_184A46256:

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single26 = zero.z

		System.Boolean boolean3 = UnityEngine.Vector3.op_Inequality()

		if (boolean3 == False)
            goto INSN_184A46430
        endif

		System.Single magnitude2 = .magnitude
		_BaseRotation = magnitude2

		System.Boolean boolean4 = UnityEngine.Physics.Raycast()

		if (boolean4 == False)
            goto INSN_184A46430
        endif
		System.Single lineOfSightWidth = this.LineOfSightWidth
		local79 = lineOfSightWidth
		time = lineOfSightWidth
		  = lineOfSightWidth * .
		  = time * .

		System.Single magnitude3 = .magnitude
		single21 = local79
		_BaseRotation = magnitude3

		System.Boolean boolean5 = UnityEngine.Physics.Raycast()

		if (boolean5 == False)
            goto INSN_184A46430
        endif
		System.Single lineOfSightWidth2 = this.LineOfSightWidth
		local79 = lineOfSightWidth2
		time = lineOfSightWidth2
		  = lineOfSightWidth2 * .
		  = time * .

		System.Single magnitude4 = .magnitude
		single21 = local79
		_BaseRotation = magnitude4

		System.Boolean boolean6 = UnityEngine.Physics.Raycast()

		INSN_184A46430:
		System.Single single27 = this._GoalPosition.z
		_BaseRotation = magnitude4
		single21 = magnitude4
		single27 = _BaseRotation

		System.Single magnitude5 = .magnitude

		if (magnitude5 > 10)
            goto INSN_184A46527
        endif

		if (3 == 3)
            goto INSN_184A46527
        endif

		this.CalculateMovement()
		UnityEngine.Transform transformToMove6 = this.TransformToMove

		transformToMove6.set_position()

		INSN_184A46527:

		if (this._IsPetFlying == local63)
            goto INSN_184A46608
        endif
		System.Single single28 = this._GoalPosition.z
		single21 = magnitude5
		_BaseRotation = magnitude5

		System.Single magnitude6 = transformToMove6.magnitude

		if (magnitude6 > 10)
            goto INSN_184A46608
        endif
		UnityEngine.Transform transformToMove7 = this.TransformToMove

		UnityEngine.Vector3 position2 = .position
		System.Single single29 = this._GoalPosition.z
		System.Single single30 = position2.z

		UnityEngine.Vector3 vector34 = .AdjustHeightForStaticCollision()
		System.Single single31 = vector34.z
		this._GoalPosition.z = single31

		INSN_184A46608:

		if (this._InitTeleport != local63)
            goto INSN_184A46618
        endif
		this._InitTeleport = True

		INSN_184A46618:

		if (this.GameplayEnableGroundDetection == local63)
            goto INSN_184A466DD
        endif

		if (this._IsPetFlying != local63)
            goto INSN_184A466DD
        endif

		System.Boolean boolean7 = this.CheckValidGround()

		if (boolean7 != False)
            goto INSN_184A466DD
        endif

		UnityEngine.Vector3 normalized2 = .normalized
		System.Single single32 = normalized2.z
		single17 = magnitude6
		_BaseRotation = magnitude6
		single32 = single17

		System.Boolean boolean8 = this.CheckValidGround()

		if (boolean8 != False)
            goto INSN_184A466DD
        endif
		this._InitTeleport = True

		INSN_184A466DD:

		if (this._InitTeleport == local63)
            goto INSN_184A468C1
        endif
		UnityEngine.Vector3 gameplayCharacterPos = this.GameplayCharacterPos
		UnityEngine.GameObject _ShowEffectInstance = this._ShowEffectInstance
		System.Single single33 = this.GameplayCharacterPos.z
		ulong local157 = 0

		_ShowEffectInstance.SetActive(local157) //(Boolean value)
		UnityEngine.GameObject _HideEffectInstance = this._HideEffectInstance
		ulong local160 = 0

		_HideEffectInstance.SetActive(local160) //(Boolean value)

		UnityEngine.Vector3 down = UnityEngine.Vector3.down
		System.Int32 _CollisionLayerMask = this._CollisionLayerMask
		System.Single single34 = down.z

		System.Boolean boolean9 = UnityEngine.Physics.Raycast()

		if (boolean9 == False)
            goto INSN_184A467ED
        endif

		this.CalculateMovement()
		UnityEngine.Transform transformToMove8 = this.TransformToMove

		transformToMove8.set_position()

		INSN_184A467ED:

		UnityEngine.Vector3 validTeleportPosition = .GetValidTeleportPosition()
		UnityEngine.GameObject _ShowEffectInstance2 = this._ShowEffectInstance
		System.Single single35 = validTeleportPosition.z

		UnityEngine.Transform transform = _ShowEffectInstance2.transform

		transform.set_position()
		UnityEngine.GameObject _ShowEffectInstance3 = this._ShowEffectInstance

		_ShowEffectInstance3.SetActive(True) //(Boolean value)
		UnityEngine.Transform transformToMove9 = this.TransformToMove

		transformToMove9.set_position()
		UnityEngine.Transform transformToMove10 = this.TransformToMove
		System.Single single36 = this.ShrinkSize.z

		transformToMove10.set_localScale()
		this._ScaleLerpFactor = local63
		this._Show = True
		this._InitTeleport = local63

		INSN_184A468C1:
		UnityEngine.Transform transformToMove11 = this.TransformToMove

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.LookRotation()

		transformToMove11.set_rotation()

		if (this._IsPetFlying == local63)
            goto INSN_184A469B6
        endif
		System.Single _BaseGoalPositionRotationSpeed = this._BaseGoalPositionRotationSpeed
		System.Single _BaseRotation2 = this._BaseRotation

		System.Single single37 = UnityEngine.Mathf.MoveTowards(_BaseRotation2, 360, _BaseGoalPositionRotationSpeed) //(Single current, Single target, Single maxDelta)
		this._BaseRotation = single37
		this._BaseRotation = local63
		System.Single _MovingHeightRandomCallTimer = this._MovingHeightRandomCallTimer

		System.Single single38 = UnityEngine.Random.Range()
		this._MovingHeightMaxVariation = single38

		System.Single single39 = UnityEngine.Random.Range()
		this._MovingHeightVariationFrequency = single39
		System.Single movingHeightRandomCallDelay = this.MovingHeightRandomCallDelay
		this._MovingHeightRandomCallTimer = movingHeightRandomCallDelay

		INSN_184A469B6:
		System.Single _LookAtInIdleTime2 = this._LookAtInIdleTime
		System.Single lookAtInIdleBaseDuration = this.LookAtInIdleBaseDuration

		if (lookAtInIdleBaseDuration <= _LookAtInIdleTime2)
            goto INSN_184A469D4
        endif

		INSN_184A469D4:
		System.Single single40 = this._LastPosition.z
		this._SecondLastPosition.z = single40
		System.Single single41 = this.GameplayCharacterPos.z
		this._LookAtInIdleTime = _LookAtInIdleTime2
		this._LastPosition.z = single35
		this._LastCharacerPos.z = single41
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void PlayHideEffect(UnityEngine.Vector3 position)
		UnityEngine.GameObject _HideEffectInstance = this._HideEffectInstance

		System.Boolean activeSelf = _HideEffectInstance.activeSelf

		if (activeSelf != False)
		    UnityEngine.GameObject _HideEffectInstance2 = this._HideEffectInstance
		    ulong local7 = 0

		    _HideEffectInstance2.SetActive(local7) //(Boolean value)
		endif
        
		UnityEngine.GameObject _HideEffectInstance3 = this._HideEffectInstance

		UnityEngine.Transform transform = _HideEffectInstance3.transform
		System.Single single = position.z

		transform.set_position()
		UnityEngine.GameObject _HideEffectInstance4 = this._HideEffectInstance

		_HideEffectInstance4.SetActive(True) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Boolean CheckValidGround(UnityEngine.Vector3 position)
		System.Single single = position.z

		UnityEngine.Vector3 down = UnityEngine.Vector3.down
		System.Int32 _CollisionLayerMask = this._CollisionLayerMask
		System.Single single2 = down.z

		System.Boolean boolean = UnityEngine.Physics.Raycast()

		if (boolean != False)

		    [instruction error - managed method being called is null]
		    ulong local12 = 0
		      = boolean.
		else
		    ulong local13 = 0
		endif
        
		return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	UnityEngine.Vector3 GetValidTeleportPosition()
		ulong local1 = 0

		if ("{il2cpp array field il2cppMethodInfo->}" == local1)

		    UnityEngine.Vector3 normalized = .normalized
		    System.Single single = normalized.z

		    System.Boolean boolean = il2cppMethodInfo.CheckValidGround()

		    if (boolean != False)
                goto INSN_184A45565
            endif

		    UnityEngine.Vector3 normalized2 = .normalized
		    System.Single single2 = normalized2.z

		    System.Boolean boolean2 = il2cppMethodInfo.CheckValidGround()

		    if (boolean2 != False)
                goto INSN_184A45565
            endif

		    UnityEngine.Vector3 normalized3 = .normalized
		    System.Single single3 = normalized3.z
		    single = single2
		    single = single2

		    System.Boolean boolean3 = il2cppMethodInfo.CheckValidGround()

		    if (boolean3 != False)
                goto INSN_184A45565
            endif

		    UnityEngine.Vector3 normalized4 = .normalized
		    System.Single single4 = normalized4.z
		    single = single3
		    single = single3
		    single4 = single
		    single = single4

		    System.Boolean boolean4 = il2cppMethodInfo.CheckValidGround()

		    if (boolean4 != False)
                goto INSN_184A45565
            endif
		else

		    UnityEngine.Vector3 normalized5 = .normalized
		    System.Single single5 = normalized5.z
		    ulong local23 = 0

		    UnityEngine.Vector3 down = UnityEngine.Vector3.down
		    ulong local27 = 0
		    System.Single single6 = down.z

		    System.Boolean boolean5 = UnityEngine.Physics.Raycast()

		    if (boolean5 != False)

		        UnityEngine.Vector3 normalized6 = .normalized
		        System.Single single7 = normalized6.z
		        ulong local33 = 0

		        UnityEngine.Vector3 down2 = UnityEngine.Vector3.down
		        System.Single single8 = down2.z

		        System.Boolean boolean6 = UnityEngine.Physics.Raycast()

		        if (boolean6 != False)

		            UnityEngine.Vector3 normalized7 = .normalized
		            System.Single single9 = normalized7.z
		            ulong local41 = 0

		            UnityEngine.Vector3 down3 = UnityEngine.Vector3.down
		            System.Single single10 = down3.z

		            System.Boolean boolean7 = UnityEngine.Physics.Raycast()

		            if (boolean7 != False)

		                UnityEngine.Vector3 normalized8 = .normalized
		                System.Single single11 = normalized8.z
		                ulong local49 = 0

		                UnityEngine.Vector3 down4 = UnityEngine.Vector3.down
		                System.Single single12 = down4.z

		                System.Boolean boolean8 = UnityEngine.Physics.Raycast()

		                if (boolean8 != False)
		                endif
                        
		            endif
                    
		            this. = single5
		            return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void CalculateMovement(UnityEngine.Vector3& currentPosition, UnityEngine.Vector3& currentDirection)
		ulong local3 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime

		System.Single single = UnityEngine.Mathf.Max(9.999999747378752E-06, deltaTime) //(Single a, Single b)

		System.Single single2 = UnityEngine.Vector3.Distance(local3, currentPosition) //(Vector3 a, Vector3 b)

		System.Single single3 = UnityEngine.Vector3.Distance(local3, currentPosition) //(Vector3 a, Vector3 b)
		ulong local15 = 0
		System.Single movementSpeed = this.MovementSpeed

		if (movementSpeed < this._OriginalMovementSpeed)

		    if (movementSpeed != this._OriginalMovementSpeed)
                goto INSN_184A4478D
            endif
		    this._AccelerationSwitch = True
		else
		    this._AccelerationSwitch = False
		endif
        
		movementSpeed = single3

		if (this._AccelerationSwitch != False)
            goto INSN_184A447A0
        endif

		INSN_184A447A0:

		System.Single single4 = UnityEngine.Mathf.Clamp(movementSpeed, 0.009999999776482582, 1) //(Single value, Single min, Single max)
		single4 = single3

		System.Single single5 = UnityEngine.Mathf.Clamp(single4, 1, 10) //(Single value, Single min, Single max)
		System.Single _CharacterVelocity = this._CharacterVelocity

		System.Single single6 = UnityEngine.Mathf.Max(3, _CharacterVelocity) //(Single a, Single b)
		System.Single autoAdjustToCharacterSpeedIncrease = this.AutoAdjustToCharacterSpeedIncrease
		_CharacterVelocity = single6

		System.Single single7 = UnityEngine.Mathf.Lerp(1, _CharacterVelocity, autoAdjustToCharacterSpeedIncrease) //(Single a, Single b, Single t)

		if (this._IsPetFlying != False)
            goto INSN_184A44946
        endif
		autoAdjustToCharacterSpeedIncrease = _CharacterVelocity

		System.Single magnitude = local3.magnitude
		System.Single goalPositionRadiusAllowance = this.GoalPositionRadiusAllowance

		if (goalPositionRadiusAllowance >= magnitude)
            goto INSN_184A4493B
        endif

		if (this._LeaveSwitch == False)
            goto INSN_184A44932
        endif
		autoAdjustToCharacterSpeedIncrease = magnitude
		magnitude = goalPositionRadiusAllowance
		goalPositionRadiusAllowance = magnitude
		ulong local34 = 0

		System.Single magnitude2 = local3.magnitude
		System.Single leaveRadiusAllowance = this.LeaveRadiusAllowance

		if (leaveRadiusAllowance >= magnitude2)
            goto INSN_184A44942
        endif

		INSN_184A44932:
		this._LeaveSwitch = False

		INSN_184A4493B:
		this._LeaveSwitch = True

		INSN_184A44942:
		ulong local37 = 0

		INSN_184A44946:
		magnitude = magnitude2
		autoAdjustToCharacterSpeedIncrease = magnitude2
		magnitude2 = leaveRadiusAllowance
		leaveRadiusAllowance = magnitude

		UnityEngine.Vector3 normalized = local3.normalized
		System.Single rotationSpeed = this.RotationSpeed

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.RotateTowards(local3, local34, autoAdjustToCharacterSpeedIncrease, rotationSpeed) //(Vector3 current, Vector3 target, Single maxRadiansDelta, Single maxMagnitudeDelta)
		System.Single local47 = local37 * this._OriginalMovementSpeed
		this.MovementSpeed = local47
		_CharacterVelocity = magnitude2
		System.Single single8 = currentPosition.z
		autoAdjustToCharacterSpeedIncrease = magnitude2
		local47 = magnitude2
		magnitude2 = autoAdjustToCharacterSpeedIncrease
		currentPosition.z = single8

		if (this.GameplayUseAbsoluteTransformation == False)
            goto INSN_184A44AD2
        endif
		System.Single single9 = this.GameplayCharacterPos.z
		currentPosition.z = single9
		System.Single single10 = this.GameplayCharacterForward.z

		INSN_184A44AD2:

		System.Single single11 = UnityEngine.Vector3.Angle(local3, local34) //(Vector3 from, Vector3 to)
		UnityEngine.Transform transformToMove = this.TransformToMove

		UnityEngine.Vector3 right = local3.right
		single11 = autoAdjustToCharacterSpeedIncrease
		  = single11 * .

		if (local15 <= rotationSpeed)
            goto INSN_184A44B59
        endif
		System.Single local60 = single11 * -1

		INSN_184A44B59:
		System.Single _TurnData = this._TurnData
		ulong local62 = 0

		if (local62 <= autoAdjustToCharacterSpeedIncrease)
            goto INSN_184A44BA5
        endif

		if (local15 > _TurnData)
            goto INSN_184A44B9E
        endif

		if (_TurnData <= local15)
            goto INSN_184A44BA5
        endif

		INSN_184A44B9E:

		INSN_184A44BA5:
		System.Single turnBendIncreaseDelta = this.TurnBendIncreaseDelta
		local47 = local60

		System.Single single12 = UnityEngine.Mathf.MoveTowards(_TurnData, local47, turnBendIncreaseDelta) //(Single current, Single target, Single maxDelta)
		this._TurnData = single12
		currentDirection.z = single10
		single12 = local47
		local47 = _TurnData

		System.Single magnitude3 = local3.magnitude
		local60 = magnitude3
		UnityEngine.Animator animator = this.Animator
		ulong local74 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(animator, local74) //(Object x, Object y)

		if (boolean == False)
            goto INSN_184A44D6E
        endif

		if (this.StupidUglyPet != False)
            goto INSN_184A44D6E
        endif
		UnityEngine.Animator animator2 = this.Animator
		System.Single _TurnData2 = this._TurnData
		System.Single local79 = _TurnData2 * 0.25
		System.Int32 float_turnData = ProjectM.Hybrid.PetView/Hashes.float_turnData

		animator2.SetFloat(float_turnData, local79) //(Int32 id, Single value)
		UnityEngine.Animator animator3 = this.Animator
		System.Single local83 =  * this.AnimSpeedMultiplier
		System.Int32 float_baseLayerAnimSpeed = ProjectM.Hybrid.PetView/Hashes.float_baseLayerAnimSpeed
		local79 = local83

		animator3.SetFloat(float_baseLayerAnimSpeed, local79) //(Int32 id, Single value)
		UnityEngine.Animator animator4 = this.Animator
		System.Single animSpeedMultiplier = this.AnimSpeedMultiplier
		System.Int32 float_animSpeedMultiplier = ProjectM.Hybrid.PetView/Hashes.float_animSpeedMultiplier

		animator4.SetFloat(float_animSpeedMultiplier, animSpeedMultiplier) //(Int32 id, Single value)
		UnityEngine.Animator animator5 = this.Animator

		if (animator5 != 0)
            goto INSN_184A44D5E
        endif

		INSN_184A44D5E:
		System.Int32 bool_movementKeyPressed = ProjectM.Hybrid.PetView/Hashes.bool_movementKeyPressed

		animator5.SetBool(bool_movementKeyPressed, True) //(Int32 id, Boolean value)

		INSN_184A44D6E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	UnityEngine.Vector3 AdjustHeightForStaticCollision(UnityEngine.Vector3 currentPos, UnityEngine.Vector3 goalPos)

		UnityEngine.Vector3 normalized = this.normalized
		System.Single single = normalized.z

		System.Single magnitude = single.magnitude
		  = currentPos.

		System.Boolean boolean = UnityEngine.Physics.Raycast()

		if (boolean != False)

		    [instruction error - managed method being called is null]
		      = boolean.

		    UnityEngine.Vector3 down = UnityEngine.Vector3.down
		      = currentPos.

		    System.Boolean boolean2 = UnityEngine.Physics.Raycast()

		    if (boolean2 != False)

		        [instruction error - managed method being called is null]
		        System.Single single2 = goalPos.z
		          = boolean2.

		        UnityEngine.Vector3 normalized2 = single2.normalized

		        System.Single magnitude2 = single2.magnitude
		        magnitude = magnitude2
		        magnitude2 = magnitude
		    else
		    endif
            
		    this. = boolean
		    return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	UnityEngine.Vector3 AdjustForStaticCollision(UnityEngine.Vector3 currentPos, UnityEngine.Vector3 goalPos)
		ulong local3 = 0

		if ( == local3)
		    goalPos.y = 0.2
		    il2cppMethodInfo. = 1045220557
		endif
        
		System.Single single = goalPos.z
		ulong local5 = 0

		UnityEngine.Vector3 normalized = this.normalized
		  = currentPos.
		ulong local7 = 0
		System.Single single2 = normalized.z
		ulong local10 = 0
		ulong local11 = 0

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(single, local10, local5) //(Single x, Single y, Single z)

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		  = currentPos.
		System.Single single3 = vector3.z
		  = currentPos.

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Euler()

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		  = currentPos.
		System.Single single4 = vector32.z

		System.Single magnitude = .magnitude
		  = currentPos.

		System.Boolean boolean = UnityEngine.Physics.Raycast()

		if (boolean == False)
            goto INSN_184A43ADA
        endif
		  = currentPos.

		[instruction error - managed method being called is null]
		  = boolean.
		System.Single single5 = goalPos.z

		System.Single single6 = UnityEngine.Vector3.Distance()
		  = currentPos.

		[instruction error - managed method being called is null]
		  = single5.
		  =  * .
		  =  * .
		  = single6 * .
		  =  * currentPos.

		INSN_184A43ADA:

		System.Single magnitude2 = .magnitude
		  = currentPos.
		System.Single single7 = goalPos.z
		magnitude = magnitude2

		System.Boolean boolean2 = UnityEngine.Physics.Raycast()

		if (boolean2 == False)
            goto INSN_184A43BF9
        endif
		  = currentPos.

		[instruction error - managed method being called is null]
		  = boolean2.
		System.Single single8 = goalPos.z

		System.Single single9 = UnityEngine.Vector3.Distance()
		  = currentPos.
		single6 = single9

		[instruction error - managed method being called is null]
		  = single8.
		  =  * .
		  =  * .
		  = single9 * .
		  =  * currentPos.

		INSN_184A43BF9:

		if (constant6 <= constant6)
            goto INSN_184A43C47
        endif

		if (constant6 <= local11)
            goto INSN_184A43C47
        endif

		if ( != local7)
            goto INSN_184A43C38
        endif
		  = currentPos.
		goalPos.y = single8

		INSN_184A43C38:
		System.Single local44 =  * 90

		INSN_184A43C47:
		  = currentPos.

		if (constant6 > local11)
            goto INSN_184A43C70
        endif

		if (single8 != 0)
            goto INSN_184A43C62
        endif
		  = currentPos.
		il2cppMethodInfo. = single8

		INSN_184A43C62:

		INSN_184A43C70:

		if (single8 != 0)
            goto INSN_184A43C7D
        endif
		  = currentPos.
		goalPos.y = single8

		INSN_184A43C7D:
		System.Single local45 =  * 90
		local44 = local45
		ulong local47 = 0

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Euler(single9, local47, local44) //(Single x, Single y, Single z)

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		System.Single single10 = goalPos.z
		this. = single10
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.PetView
	System.Void .ctor()
		this.ShrinkSize.z = local2
		this.SensorAngle = 30
		this.AngleFactor = 0.3
		this.DistanceFactor = 0.5
		this.RayLength = 1.3
		this.LineOfSightWidth = 1
		this.AnimationVelocity = 4
		this.BaseLayerAnimSpeedMultiplier = 1
		this.AnimSpeedMultiplier = 1
		this.RotationSpeed = 5
		this.MovementSpeed = 3
		this.AccelerationDistance = 1
		this.DeaccelerationDistance = 1
		this.TurnBendIncreaseDelta = 5
		this.TurnBendDecreaseDelta = 3
		this.AutoAdjustToCharacterSpeedIncrease = 1
		this.GoalPositionRadiusAllowance = 1.5
		this.LeaveRadiusAllowance = 2
		this.SpeedIncreaseDistanceTreshold = 1.5
		this.LookAtInIdleBaseDuration = 10
		this.LookAtBlendInDuration = 1.5
		this.LookAtBlendOutDuration = 1.5
		this.ShowScaleUpDuration = 0.2
		this.HideScaleDownDuration = 0.2
		this.BaseGoalPositionRotationSpeed = 120
		this.GameplayFlyingPetBaseHeight = 1.523672
		this._AccelerationSwitch = True

		base..ctor()
		return


