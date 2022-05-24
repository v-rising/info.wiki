Type: CritterSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.OldCritter.CritterSpawn
	System.Void Reset()
		this._HasEscaped = False
		ulong local1 = 0
		this._IsSpawned = False
		ProjectM.Critter[] _Critters = this._Critters

		while (local1 < _Critters.Length)
		    UnityEngine.Vector3[] _OriginalCritterPositions = this._OriginalCritterPositions
		    UnityEngine.Vector3[] _CritterPositions = this._CritterPositions
		    System.Int32 0 = 0
		    _CritterPositions[1] = _OriginalCritterPositions
		    ProjectM.Critter[] _Critters2 = this._Critters
		    ProjectM.Critter critter = _Critters2[local1]

		    UnityEngine.GameObject gameObject = critter.gameObject
		    System.Int64 local10 = 1

		    gameObject.SetActive(local10) //(Boolean value)
		    ProjectM.Critter[] _Critters3 = this._Critters
		    ProjectM.Critter critter2 = _Critters3[local1]
		    UnityEngine.Vector3[] _OriginalCritterPositions2 = this._OriginalCritterPositions
		    UnityEngine.Transform transformToMove = critter2.TransformToMove

		    transformToMove.set_position()
		    ProjectM.Critter[] _Critters4 = this._Critters
		    ProjectM.Critter critter3 = _Critters4[local1]
		    UnityEngine.Quaternion[] _OriginalCritterRotations = this._OriginalCritterRotations
		    UnityEngine.Transform transformToMove2 = critter3.TransformToMove
		    System.Int32 2 = 2
		     += 2

		    transformToMove2.set_rotation()
		    ProjectM.Critter[] _Critters5 = this._Critters
		    System.Single[] _OriginalRotationSpeed = this._OriginalRotationSpeed
		    ProjectM.Critter critter4 = _Critters5[local1]
		    System.Single single = _OriginalRotationSpeed[local1]
		    critter4.RotationSpeed = single
		    ProjectM.Critter[] _Critters6 = this._Critters
		    System.Single[] _OriginalMovementSpeed = this._OriginalMovementSpeed
		    ProjectM.Critter critter5 = _Critters6[local1]
		    System.Single single2 = _OriginalMovementSpeed[local1]
		    critter5.MovementSpeed = single2
		    ProjectM.Critter[] _Critters7 = this._Critters
		    ProjectM.Critter critter6 = _Critters7[local1]
		    critter6.Escape = False
		    ProjectM.Critter[] _Critters8 = this._Critters
		    ProjectM.Critter critter7 = _Critters8[local1]

		    UnityEngine.GameObject gameObject2 = critter7.gameObject
		    ulong local36 = 0

		    gameObject2.SetActive(local36) //(Boolean value)
		    ProjectM.Critter[] _Critters9 = this._Critters
		    local1 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OldCritter.CritterSpawn
	System.Void Awake()

		ProjectM.Critter[] componentsInChildren = base.GetComponentsInChildren<ProjectM.Critter>()
		this._Critters = componentsInChildren
		ProjectM.Critter[] _Critters = this._Critters
		ulong local3 = 0
		System.Int32 length = _Critters.Length

		if (local3 < length)
		    ProjectM.Critter critter = _Critters[local3]

		    UnityEngine.GameObject gameObject = critter.gameObject
		    ulong local9 = 0

		    gameObject.SetActive(local9) //(Boolean value)
		    local3 += 1
		endif
        

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		this._SelfPosition.z = single
		ProjectM.Critter[] _Critters2 = this._Critters
		System.Int32 length2 = _Critters2.Length
		UnityEngine.Vector3[] local17 = new UnityEngine.Vector3[length2]
		this._CritterPositions = local17
		ProjectM.Critter[] _Critters3 = this._Critters
		System.Int32 length3 = _Critters3.Length
		UnityEngine.Vector3[] local20 = new UnityEngine.Vector3[length3]
		this._OriginalCritterPositions = local20
		ProjectM.Critter[] _Critters4 = this._Critters
		System.Int32 length4 = _Critters4.Length
		UnityEngine.Quaternion[] local23 = new UnityEngine.Quaternion[length4]
		this._OriginalCritterRotations = local23
		ProjectM.Critter[] _Critters5 = this._Critters
		System.Int32 length5 = _Critters5.Length
		System.Single[] local27 = new System.Single[length5]
		this._OriginalMovementSpeed = local27
		ProjectM.Critter[] _Critters6 = this._Critters
		System.Int32 length6 = _Critters6.Length
		System.Single[] local30 = new System.Single[length6]
		this._OriginalRotationSpeed = local30
		UnityEngine.Vector3[] _CritterPositions = this._CritterPositions

		while (local3 < _CritterPositions.Length)
		    ProjectM.Critter[] _Critters7 = this._Critters
		    ProjectM.Critter critter2 = _Critters7[local3]
		    UnityEngine.Transform transformToMove = critter2.TransformToMove

		    UnityEngine.Vector3 position2 = .position
		    System.Int32 0 = 0
		    System.Single single2 = position2.z
		    _CritterPositions[1] = single2
		    UnityEngine.Vector3[] _CritterPositions2 = this._CritterPositions
		    UnityEngine.Vector3[] _OriginalCritterPositions = this._OriginalCritterPositions
		    _OriginalCritterPositions[1] = _CritterPositions2
		    ProjectM.Critter[] _Critters8 = this._Critters
		    ProjectM.Critter critter3 = _Critters8[local3]
		    UnityEngine.Transform transformToMove2 = critter3.TransformToMove

		    UnityEngine.Quaternion rotation = .rotation
		    System.Int32 2 = 2
		     += 2
		    ProjectM.Critter[] _Critters9 = this._Critters
		    ProjectM.Critter critter4 = _Critters9[local3]
		    System.Single[] _OriginalMovementSpeed = this._OriginalMovementSpeed
		    System.Single movementSpeed = critter4.MovementSpeed
		    _OriginalMovementSpeed[0] = movementSpeed
		    ProjectM.Critter[] _Critters10 = this._Critters
		    ProjectM.Critter critter5 = _Critters10[local3]
		    System.Single[] _OriginalRotationSpeed = this._OriginalRotationSpeed
		    System.Single rotationSpeed = critter5.RotationSpeed
		    local3 += 1
		    _OriginalRotationSpeed[0] = rotationSpeed
		    UnityEngine.Vector3[] _CritterPositions3 = this._CritterPositions
		endwhile
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OldCritter.CritterSpawn
	System.Void OnTriggerEnter(UnityEngine.Collider collider)

		if (this._WantToEscape == False)
		    ProjectM.Critter[] _Critters = this._Critters
		    ulong local3 = 0

		    while (local3 < _Critters.Length)
		        ProjectM.Critter critter = _Critters[local3]

		        if (critter.Escape == False)
		            UnityEngine.Transform escapePoint = critter.EscapePoint

		            UnityEngine.Vector3 position = .position
		            System.Single single = position.z
		            critter.GoalPoint.z = single
		            System.Single movementSpeed = critter.MovementSpeed
		            System.Single local10 = movementSpeed * this.EscapeSpeedMultiplier
		            critter.MovementSpeed = local10
		            System.Single rotationSpeed = critter.RotationSpeed
		            System.Single local12 = rotationSpeed * this.EscapeSpeedMultiplier
		            critter.RotationSpeed = local12
		            critter.Escape = True
		        endif
                
		        ProjectM.Critter[] _Critters2 = this._Critters
		        local3 += 1
		    endwhile
            
		    this._WantToEscape = True
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OldCritter.CritterSpawn
	System.Void Update()
		ulong local1 = 0
		ulong local2 = 0
		System.Boolean _IsSpawned = this._IsSpawned

		if (_IsSpawned == False)

		    if (this._HasEscaped == local2)
		        ProjectM.CritterLODCollider lODCollider = this.LODCollider

		        if (lODCollider.Spawn == local2)
                    goto INSN_184B7CB30
                endif
		        ProjectM.Critter[] _Critters = this._Critters

		        while (local2 < _Critters.Length)
		            ProjectM.Critter critter = _Critters[local2]

		            UnityEngine.GameObject gameObject = critter.gameObject

		            gameObject.SetActive(True) //(Boolean value)
		            ProjectM.Critter[] _Critters2 = this._Critters
		            local2 += 1
		        endwhile
                
		        this._IsSpawned = True
		    endif
            
		    ProjectM.CritterLODCollider lODCollider2 = this.LODCollider

		    if (lODCollider2.Spawn != local2)
                goto INSN_184B7CB32
            endif
		    ProjectM.Critter[] _Critters3 = this._Critters

		    if (local2 < _Critters3.Length)
		        ProjectM.Critter critter2 = _Critters3[local2]

		        UnityEngine.GameObject gameObject2 = critter2.gameObject
		        ulong local17 = 0

		        gameObject2.SetActive(local17) //(Boolean value)
		        ProjectM.Critter[] _Critters4 = this._Critters
		        local2 += 1

		        if (_Critters4 == 0)
		        endwhile
                
		        goto INSN_184B7CC41
                
		    endif
            

		    if (_IsSpawned == False)

		        INSN_184B7CB30:
		        ulong local19 = 0

		        INSN_184B7CB32:

		        if (local19 == 0)
                    goto INSN_184B7CC45
                endif

		        if (this._WantToEscape == local2)
                    goto INSN_184B7CB44
                endif
		        this._HasEscaped = True

		        INSN_184B7CB44:
		        ulong local20 = 0

		        System.Single deltaTime = UnityEngine.Time.deltaTime
		        ProjectM.Critter[] _Critters5 = this._Critters
		        ulong local23 = 0

		        while (local2 < _Critters5.Length)
		            ProjectM.Critter critter3 = _Critters5[local2]

		            UnityEngine.GameObject gameObject3 = critter3.gameObject

		            System.Boolean activeSelf = gameObject3.activeSelf

		            if (activeSelf != False)
		                UnityEngine.Vector3[] _CritterPositions = this._CritterPositions
		                System.Int32 0 = 0

		                critter3.UpdateCritter()
		                System.Single restDuration = critter3.RestDuration

		                if (restDuration <= local23)

		                    if (critter3.Stationary == local2)
		                    else
		                        this._IsSpawned = False

		                        INSN_184B7CC45:
		                        return
		                    endif
                            

		                    if (critter3.Escape == local2)
                                goto INSN_184B7D467
                            endif
		                endif
                        
		                System.Single escapeDelayTimer = critter3.EscapeDelayTimer

		                if (escapeDelayTimer <= local23)
                            goto INSN_184B7CD09
                        endif
		                ulong local33 = 0
		                critter3.EscapeDelayTimer = escapeDelayTimer

		                INSN_184B7CD09:

		                if (critter3.UseSpecialFleeAnimation == local2)
                            goto INSN_184B7CD70
                        endif
		                UnityEngine.Animator animator = critter3.Animator
		                System.Int32 bool_escape = ProjectM.OldCritter.CritterSpawn/Hashes.bool_escape

		                animator.SetBool(bool_escape, True) //(Int32 id, Boolean value)

		                INSN_184B7CD70:

		                if (local33 == 0)
                            goto INSN_184B7D3A7
                        endif

		                if (critter3.ScaleDownDuringEscape == local2)
                            goto INSN_184B7CE39
                        endif
		                System.Single single = critter3.GoalPoint.z
		                ulong local39 = 0

		                System.Single magnitude = .magnitude

		                System.Single single2 = UnityEngine.Mathf.Clamp(magnitude, 0.009999999776482582, 1) //(Single value, Single min, Single max)
		                UnityEngine.Transform transformToMove = critter3.TransformToMove

		                transformToMove.localScale = local39

		                INSN_184B7CE39:

		                if (critter3.Stationary == local2)
                            goto INSN_184B7CE48
                        endif

		                INSN_184B7CE48:
		                System.Single single3 = critter3.GoalPoint.z

		                UnityEngine.Vector3 normalized = transformToMove.normalized
		                UnityEngine.Transform transformToMove2 = critter3.TransformToMove
		                System.Single rotationSpeedDuringEscape = critter3.RotationSpeedDuringEscape

		                if (rotationSpeedDuringEscape > local23)
                            goto INSN_184B7CF08
                        endif

		                UnityEngine.Vector3 forward = transformToMove.forward

		                INSN_184B7CF08:

		                UnityEngine.Vector3 forward2 = transformToMove.forward

		                UnityEngine.Vector3 forward3 = transformToMove.forward

		                UnityEngine.Vector3 vector3 = UnityEngine.Vector3.RotateTowards()
		                System.Single single4 = vector3.z

		                if (critter3.UseAdditiveTurnAnimations == local2)
                            goto INSN_184B7D10E
                        endif
		                UnityEngine.Transform transformToMove3 = critter3.TransformToMove

		                UnityEngine.Vector3 forward4 = transformToMove.forward

		                System.Single single5 = UnityEngine.Vector3.Angle()
		                UnityEngine.Transform transformToMove4 = critter3.TransformToMove

		                UnityEngine.Vector3 right = transformToMove.right

		                if (single5 <= local23)
                            goto INSN_184B7D10E
                        endif
		                  =  * .
		                UnityEngine.Animator animator2 = critter3.Animator
		                  =  * .
		                  = single4 * .

		                if (constant71 > local23)
                            goto INSN_184B7D0CC
                        endif

		                INSN_184B7D0CC:
		                ulong local76 = 0
		                System.Int32 bool_turnLeft = ProjectM.OldCritter.CritterSpawn/Hashes.bool_turnLeft

		                animator2.SetBool(bool_turnLeft, local76) //(Int32 id, Boolean value)

		                INSN_184B7D10E:
		                UnityEngine.Transform transformToMove5 = critter3.TransformToMove

		                UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		                transformToMove5.set_rotation()
		                UnityEngine.Transform transformToMove6 = critter3.TransformToMove

		                UnityEngine.Vector3 forward5 = transformToMove5.forward
		                System.Single movementSpeed = critter3.MovementSpeed
		                System.Single single6 = forward5.z
		                local62 = movementSpeed
		                  = movementSpeed * .
		                single4 = local62
		                single4 = local62

		                System.Single magnitude2 = .magnitude
		                System.Single local91 =  * critter3.AnimSpeedMultiplier

		                System.Single single7 = UnityEngine.Mathf.Max(local91, 0.0010000000474974513) //(Single a, Single b)
		                System.Single animSpeedMultiplier = critter3.AnimSpeedMultiplier

		                System.Single single8 = UnityEngine.Mathf.Max(animSpeedMultiplier, 0.0010000000474974513) //(Single a, Single b)

		                if (critter3.UseAdditiveTurnAnimations == local2)
                            goto INSN_184B7D2CE
                        endif
		                UnityEngine.Animator animator3 = critter3.Animator
		                System.Int32 turnLayerIndex = critter3.TurnLayerIndex

		                System.Single layerWeight = animator3.GetLayerWeight(turnLayerIndex) //(Int32 layerIndex)
		                System.Single layerLerpStepSize = critter3.LayerLerpStepSize
		                System.Single additivePoseStrength = critter3.AdditivePoseStrength

		                System.Single single9 = UnityEngine.Mathf.Lerp(layerWeight, additivePoseStrength, layerLerpStepSize) //(Single a, Single b, Single t)
		                single9 = single7
		                System.Single local105 = single9 * 2

		                System.Single single10 = UnityEngine.Mathf.Clamp01(local105) //(Single value)
		                layerLerpStepSize = single10

		                animator3.SetLayerWeight(turnLayerIndex, layerLerpStepSize) //(Int32 layerIndex, Single weight)

		                INSN_184B7D2CE:
		                UnityEngine.Animator animator4 = critter3.Animator
		                System.Single local109 = single7 * critter3.BaseLayerAnimSpeedMultiplier
		                layerLerpStepSize = local109
		                System.Int32 float_baseLayerAnimSpeed = ProjectM.OldCritter.CritterSpawn/Hashes.float_baseLayerAnimSpeed

		                animator4.SetFloat(float_baseLayerAnimSpeed, layerLerpStepSize) //(Int32 id, Single value)
		                UnityEngine.Animator animator5 = critter3.Animator
		                layerLerpStepSize = single8
		                System.Int32 float_animSpeedMultiplier = ProjectM.OldCritter.CritterSpawn/Hashes.float_animSpeedMultiplier

		                animator5.SetFloat(float_animSpeedMultiplier, layerLerpStepSize) //(Int32 id, Single value)
		                UnityEngine.Transform transformToMove7 = critter3.TransformToMove

		                transformToMove7.set_position()
		                UnityEngine.Vector3[] _CritterPositions2 = this._CritterPositions
		                _CritterPositions2[1] = turnLayerIndex

		                INSN_184B7D3A7:
		                System.Single single11 = critter3.GoalPoint.z

		                System.Single magnitude3 = .magnitude
		                System.Single goalPositionRadiusAllowance = critter3.GoalPositionRadiusAllowance

		                if (goalPositionRadiusAllowance <= magnitude3)
                            goto INSN_184B7D6EC
                        endif

		                UnityEngine.GameObject gameObject4 = critter3.gameObject
		                ulong local126 = 0

		                gameObject4.SetActive(local126) //(Boolean value)

		                System.Single single12 = UnityEngine.Random.Range()
		                critter3.RestDuration = single12

		                INSN_184B7D467:
		                UnityEngine.Animator animator6 = critter3.Animator
		                System.Int32 float_baseLayerAnimSpeed2 = ProjectM.OldCritter.CritterSpawn/Hashes.float_baseLayerAnimSpeed

		                animator6.SetFloat(float_baseLayerAnimSpeed2, local23) //(Int32 id, Single value)
		                UnityEngine.Animator animator7 = critter3.Animator
		                System.Single animSpeedMultiplier2 = critter3.AnimSpeedMultiplier
		                System.Int32 float_animSpeedMultiplier2 = ProjectM.OldCritter.CritterSpawn/Hashes.float_animSpeedMultiplier

		                animator7.SetFloat(float_animSpeedMultiplier2, animSpeedMultiplier2) //(Int32 id, Single value)

		                if (critter3.Stationary != local2)
                            goto INSN_184B7D6EC
                        endif
		                single12 = local138
		                ulong local140 = 0

		                System.Int32 int32 = UnityEngine.Random.Range(local140, 360) //(Int32 minInclusive, Int32 maxExclusive)
		                ulong local142 = 0

		                UnityEngine.Vector3 up = UnityEngine.Vector3.up
		                System.Single single13 = up.z

		                UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis(single12, local142) //(Single angle, Vector3 axis)

		                UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		                System.Single single14 = this._SelfPosition.z
		                System.Single movementRadius = this.MovementRadius

		                System.Single single15 = UnityEngine.Random.Range(local23, movementRadius) //(Single minInclusive, Single maxInclusive)
		                local62 = single9
		                movementSpeed = single9
		                single15 = single5
		                single9 = movementSpeed
		                single15 = movementSpeed

		                System.Single magnitude4 = single14.magnitude
		                System.Single minDistanceToGoalPoint = this.MinDistanceToGoalPoint

		                if (minDistanceToGoalPoint <= magnitude4)
                            goto INSN_184B7D6CC
                        endif

		                UnityEngine.Vector3 normalized2 = single14.normalized
		                single9 = magnitude4
		                minDistanceToGoalPoint = magnitude4

		                INSN_184B7D6CC:
		                critter3.GoalPoint.z = int32
		                System.Single restDuration2 = critter3.RestDuration
		                critter3.RestDuration = restDuration2

		                INSN_184B7D6EC:
		                System.Single single16 = this._SelfPosition.z
		                magnitude4 = restDuration2

		                System.Single magnitude5 = .magnitude

		                if (magnitude5 <= this.MovementRadius)
                            goto INSN_184B7D929
                        endif
		                ulong local166 = 0

		                System.Int32 int322 = UnityEngine.Random.Range(local166, 360) //(Int32 minInclusive, Int32 maxExclusive)
		                ulong local168 = 0
		                int32 = int322

		                UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		                System.Single single17 = up2.z

		                UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.AngleAxis(magnitude5, local168) //(Single angle, Vector3 axis)

		                UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		                System.Single single18 = this._SelfPosition.z
		                System.Single movementRadius2 = this.MovementRadius

		                System.Single single19 = UnityEngine.Random.Range(local23, movementRadius2) //(Single minInclusive, Single maxInclusive)
		                movementSpeed = single9
		                single19 = single5
		                single9 = movementSpeed
		                single19 = movementSpeed

		                System.Single magnitude6 = single18.magnitude
		                System.Single minDistanceToGoalPoint2 = this.MinDistanceToGoalPoint

		                if (minDistanceToGoalPoint2 <= magnitude6)
                            goto INSN_184B7D915
                        endif

		                UnityEngine.Vector3 normalized3 = single18.normalized
		                System.Single minDistanceToGoalPoint3 = this.MinDistanceToGoalPoint
		                single9 = minDistanceToGoalPoint3
		                  = minDistanceToGoalPoint3 * .
		                magnitude6 = minDistanceToGoalPoint2

		                INSN_184B7D915:
		                critter3.GoalPoint.z = int32
		                System.Single outOfBoundsCallFrequency = this.OutOfBoundsCallFrequency
		                critter3.OutOfBoundsTimer = outOfBoundsCallFrequency

		                INSN_184B7D929:

		                if (magnitude2 <= local23)
                            goto INSN_184B7DBFF
                        endif
		                UnityEngine.Transform transformToMove8 = critter3.TransformToMove

		                UnityEngine.Vector3 forward6 = single18.forward
		                System.Single single20 = forward6.z
		                ProjectM.Critter[] _Critters6 = this._Critters

		                if (local2 >= _Critters6.Length)
                            goto INSN_184B7DBD8
                        endif

		                if (local2 == null)
                            goto INSN_184B7DBD1
                        endif
		                UnityEngine.Vector3[] _CritterPositions3 = this._CritterPositions
		                System.Int32 0 = 0
		                magnitude6 = minDistanceToGoalPoint3
		                minDistanceToGoalPoint2 = minDistanceToGoalPoint3

		                System.Single sqrMagnitude = .sqrMagnitude
		                System.Single avoidThreshold = this.AvoidThreshold

		                if (avoidThreshold <= sqrMagnitude)
                            goto INSN_184B7DBD1
                        endif

		                System.Single magnitude7 = .magnitude
		                single9 = magnitude7
		                UnityEngine.AnimationCurve angleFactor = this.AngleFactor

		                System.Single single21 = angleFactor.Evaluate()
		                UnityEngine.AnimationCurve distanceFactor = this.DistanceFactor
		                magnitude2 = single21
		                System.Single distanceMultiplier = this.DistanceMultiplier

		                System.Single single22 = distanceFactor.Evaluate(distanceMultiplier) //(Single time)
		                single9 = single22

		                if (single9 <= this.AvoidThreshold)
                            goto INSN_184B7DBD1
                        endif

		                UnityEngine.Vector3 up3 = UnityEngine.Vector3.up

		                UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Cross()
		                single22 = distanceMultiplier
		                  = distanceMultiplier * .
		                  = single22 * .
		                  = distanceMultiplier * .

		                System.Single single23 = UnityEngine.Mathf.Sign(single22) //(Single f)
		                UnityEngine.AnimationCurve steeringFactorCurve = this.SteeringFactorCurve
		                magnitude2 = single23
		                ulong local215 = 0
		                single23 = single9

		                System.Single single24 = UnityEngine.Mathf.Clamp01(single23) //(Single value)
		                distanceMultiplier = single24

		                System.Single single25 = steeringFactorCurve.Evaluate(distanceMultiplier) //(Single time)
		                System.Single steeringFactor = this.SteeringFactor

		                UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Euler(single25, local23, steeringFactor) //(Single x, Single y, Single z)

		                UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		                System.Single single26 = vector35.z

		                INSN_184B7DBD1:
		                local2 += 1

		                INSN_184B7DBD8:
		                UnityEngine.Transform transformToMove9 = critter3.TransformToMove

		                transformToMove9.forward = local215

		                INSN_184B7DBFF:
		                System.Single outOfBoundsTimer = critter3.OutOfBoundsTimer

		                if (outOfBoundsTimer <= local23)
                            goto INSN_184B7DC1A
                        endif
		                critter3.OutOfBoundsTimer = outOfBoundsTimer
		            endif
                    
		            ProjectM.Critter[] _Critters7 = this._Critters
		            local2 += 1

		            if (_Critters7 == 0)
		            endwhile
                    
		            goto INSN_184B7CC45
                    
		            throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OldCritter.CritterSpawn
	System.Void OnDrawGizmosSelected()

		ProjectM.Critter[] componentsInChildren = base.GetComponentsInChildren<ProjectM.Critter>()

		UnityEngine.Color white = UnityEngine.Color.white

		UnityEngine.Gizmos.set_color()
		ulong local6 = 0
		System.Int32 length = componentsInChildren.Length

		if (local6 < length)
		    ProjectM.Critter critter = componentsInChildren[local6]

		    UnityEngine.Transform transform = critter.transform

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z

		    UnityEngine.Gizmos.DrawWireSphere()
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OldCritter.CritterSpawn
	System.Void .ctor()
		this.MovementRadius = 5
		this.EscapeSpeedMultiplier = 3

		base..ctor()
		return


