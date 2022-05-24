Type: IKSolverVR


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void SetToReferences(RootMotion.FinalIK.VRIK/References references)

		System.Boolean isFilled = references.isFilled

		if (isFilled != False)

		    UnityEngine.Transform[] transforms = references.GetTransforms()
		    this.solverTransforms = transforms
		    UnityEngine.Transform[] solverTransforms = this.solverTransforms
		    UnityEngine.Transform local7 = solverTransforms[3]
		    ulong local9 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(local7, local9) //(Object x, Object y)
		    UnityEngine.Transform[] solverTransforms2 = this.solverTransforms
		    this.hasChest = boolean
		    UnityEngine.Transform local12 = solverTransforms2[4]
		    ulong local14 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local12, local14) //(Object x, Object y)
		    UnityEngine.Transform[] solverTransforms3 = this.solverTransforms
		    this.hasNeck = boolean2
		    UnityEngine.Transform local17 = solverTransforms3[6]
		    ulong local19 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(local17, local19) //(Object x, Object y)

		    if (boolean3 == False)
		    else
		        UnityEngine.Transform[] solverTransforms4 = this.solverTransforms
		        UnityEngine.Transform local22 = solverTransforms4[10]
		        ulong local24 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(local22, local24) //(Object x, Object y)
		    endif
            
		    this.hasShoulders = boolean4
		    UnityEngine.Transform[] solverTransforms5 = this.solverTransforms
		    UnityEngine.Transform local27 = solverTransforms5[17]
		    ulong local29 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(local27, local29) //(Object x, Object y)

		    if (boolean5 != False)
                goto INSN_184F75A7F
            endif

		    INSN_184F75A7F:
		    UnityEngine.Transform[] solverTransforms6 = this.solverTransforms
		    UnityEngine.Transform local32 = solverTransforms6[21]
		    ulong local34 = 0

		    System.Boolean boolean6 = UnityEngine.Object.op_Inequality(local32, local34) //(Object x, Object y)
		    this.hasToes = boolean6
		    UnityEngine.Transform[] solverTransforms7 = this.solverTransforms
		    UnityEngine.Transform local37 = solverTransforms7[14]
		    ulong local39 = 0

		    System.Boolean boolean7 = UnityEngine.Object.op_Inequality(local37, local39) //(Object x, Object y)
		    this.hasLegs = boolean7
		    UnityEngine.Transform[] solverTransforms8 = this.solverTransforms
		    System.Int32 length = solverTransforms8.Length
		    UnityEngine.Vector3[] local43 = new UnityEngine.Vector3[length]
		    this.readPositions = local43
		    UnityEngine.Transform[] solverTransforms9 = this.solverTransforms
		    System.Int32 length2 = solverTransforms9.Length
		    UnityEngine.Quaternion[] local46 = new UnityEngine.Quaternion[length2]
		    this.readRotations = local46

		    this.DefaultAnimationCurves()

		    this.GuessHandOrientations(references, True) //(References references, Boolean onlyIfZero)
		    return
		endif
        

		UnityEngine.Debug.LogError("Invalid references, one or more Transforms are missing.") //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void GuessHandOrientations(RootMotion.FinalIK.VRIK/References references, System.Boolean onlyIfZero)

		System.Boolean isFilled = references.isFilled

		if (isFilled != False)
		    RootMotion.FinalIK.IKSolverVR/Arm leftArm = this.leftArm

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    System.Boolean boolean = UnityEngine.Vector3.op_Equality()
		    ulong local12 = 0

		    if (boolean == False)

		        if (onlyIfZero == False)
		        endif
                
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm2 = this.leftArm

		        UnityEngine.Vector3 vector3 = references.GuessWristToPalmAxis()
		        System.Single single = vector3.z
		        leftArm2.wristToPalmAxis.z = single
		    endif
            
		    RootMotion.FinalIK.IKSolverVR/Arm leftArm3 = this.leftArm

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		    System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		    if (boolean2 != False)
                goto INSN_184F73EE5
            endif

		    if (onlyIfZero != False)
                goto INSN_184F73F23
            endif

		    INSN_184F73EE5:
		    RootMotion.FinalIK.IKSolverVR/Arm leftArm4 = this.leftArm

		    UnityEngine.Vector3 vector32 = references.GuessPalmToThumbAxis()
		    System.Single single2 = vector32.z
		    leftArm4.palmToThumbAxis.z = single2

		    INSN_184F73F23:
		    RootMotion.FinalIK.IKSolverVR/Arm rightArm = this.rightArm

		    UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero

		    System.Boolean boolean3 = UnityEngine.Vector3.op_Equality()

		    if (boolean3 != False)
                goto INSN_184F73F80
            endif

		    if (onlyIfZero != False)
                goto INSN_184F73FB8
            endif

		    INSN_184F73F80:
		    RootMotion.FinalIK.IKSolverVR/Arm rightArm2 = this.rightArm

		    UnityEngine.Vector3 vector33 = references.GuessWristToPalmAxis()
		    System.Single single3 = vector33.z
		    rightArm2.wristToPalmAxis.z = single3

		    INSN_184F73FB8:
		    RootMotion.FinalIK.IKSolverVR/Arm rightArm3 = this.rightArm

		    UnityEngine.Vector3 zero4 = UnityEngine.Vector3.zero

		    System.Boolean boolean4 = UnityEngine.Vector3.op_Equality()

		    if (boolean4 != False)
                goto INSN_184F7401B
            endif

		    if (onlyIfZero != False)
                goto INSN_184F74055
            endif

		    INSN_184F7401B:
		    RootMotion.FinalIK.IKSolverVR/Arm rightArm4 = this.rightArm

		    UnityEngine.Vector3 vector34 = references.GuessPalmToThumbAxis()
		    System.Single single4 = vector34.z
		    rightArm4.palmToThumbAxis.z = single4

		    INSN_184F74055:
		    return
		endif
        
		UnityEngine.Transform root = references.root

		UnityEngine.Debug.LogWarning("VRIK References are not filled in, can not guess hand orientations. Right-click on VRIK header and slect 'Guess Hand Orientations' when you have filled in the References.", root) //(Object message, Object context)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void DefaultAnimationCurves()
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion = this.locomotion

		if (locomotion.stepHeight == 0)
		    UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		    animationCurve..ctor()
		    locomotion.stepHeight = animationCurve
		endif
        

		if (locomotion.heelHeight != 0)
            goto INSN_184F72C8F
        endif
		UnityEngine.AnimationCurve animationCurve2 = new UnityEngine.AnimationCurve()

		animationCurve2..ctor()
		locomotion.heelHeight = animationCurve2
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion2 = this.locomotion

		INSN_184F72C8F:
		UnityEngine.AnimationCurve stepHeight = locomotion2.stepHeight

		UnityEngine.Keyframe[] keys = stepHeight.keys

		if (keys.Length != 0)
            goto INSN_184F72CF2
        endif
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion3 = this.locomotion
		UnityEngine.AnimationCurve stepHeight2 = locomotion3.stepHeight

		UnityEngine.Keyframe[] sineKeyframes = RootMotion.FinalIK.IKSolverVR.GetSineKeyframes(0.029999999329447746) //(Single mag)

		stepHeight2.keys = sineKeyframes

		INSN_184F72CF2:
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion4 = this.locomotion
		UnityEngine.AnimationCurve heelHeight = locomotion4.heelHeight

		UnityEngine.Keyframe[] keys2 = heelHeight.keys

		if (keys2.Length != 0)
            goto INSN_184F72D4C
        endif
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion5 = this.locomotion
		UnityEngine.AnimationCurve heelHeight2 = locomotion5.heelHeight

		UnityEngine.Keyframe[] sineKeyframes2 = RootMotion.FinalIK.IKSolverVR.GetSineKeyframes(0.029999999329447746) //(Single mag)

		heelHeight2.keys = sineKeyframes2

		INSN_184F72D4C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void AddPositionOffset(RootMotion.FinalIK.IKSolverVR/PositionOffset positionOffset, UnityEngine.Vector3 value)

		if (positionOffset <= 8)
		    System.Int32 local3 = positionOffset.value__
		    positionOffset += constant2
		    RootMotion.FinalIK.IKSolverVR/Spine spine = this.spine
		    System.Single single = spine.pelvisPositionOffset.z
		    spine.pelvisPositionOffset.z = single
		endif
        
		return
		RootMotion.FinalIK.IKSolverVR/Spine spine2 = this.spine
		System.Single single2 = spine2.chestPositionOffset.z
		spine2.chestPositionOffset.z = single2
		return
		RootMotion.FinalIK.IKSolverVR/Spine spine3 = this.spine
		System.Single single3 = spine3.headPositionOffset.z
		spine3.headPositionOffset.z = single3
		return
		RootMotion.FinalIK.IKSolverVR/Arm leftArm = this.leftArm
		System.Single single4 = leftArm.handPositionOffset.z
		leftArm.handPositionOffset.z = single4
		return
		endwhile
    
		goto INSN_184F72963
    
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg = this.leftLeg
		System.Single single5 = leftLeg.footPositionOffset.z
		leftLeg.footPositionOffset.z = single5
		return
		endwhile

		goto INSN_184F72963

		RootMotion.FinalIK.IKSolverVR/Leg rightLeg = this.rightLeg
		System.Single single6 = rightLeg.heelPositionOffset.z
		rightLeg.heelPositionOffset.z = single6
		return

		INSN_184F72963:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void AddRotationOffset(RootMotion.FinalIK.IKSolverVR/RotationOffset rotationOffset, UnityEngine.Vector3 value)
		System.Int32 local3 = rotationOffset.value__
		System.Single single = value.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		if (local3 != 0)

		    if (local3 != 0)

		        if (local3 == 1)
		            RootMotion.FinalIK.IKSolverVR/Spine spine = this.spine
		            UnityEngine.Quaternion headRotationOffset = spine.headRotationOffset

		            UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		            spine.headRotationOffset = constant10
		        endif
                
		        return
		    endif
            
		    RootMotion.FinalIK.IKSolverVR/Spine spine2 = this.spine
		    UnityEngine.Quaternion chestRotationOffset = spine2.chestRotationOffset

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		    spine2.chestRotationOffset = constant17
		    return
		endif
        
		RootMotion.FinalIK.IKSolverVR/Spine spine3 = this.spine
		UnityEngine.Quaternion pelvisRotationOffset = spine3.pelvisRotationOffset

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		spine3.pelvisRotationOffset = constant24
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void AddRotationOffset(RootMotion.FinalIK.IKSolverVR/RotationOffset rotationOffset, UnityEngine.Quaternion value)

		if (rotationOffset != 0)

		    if (rotationOffset != 0)

		        if (rotationOffset == 1)
		            RootMotion.FinalIK.IKSolverVR/Spine spine = this.spine
		            UnityEngine.Quaternion headRotationOffset = spine.headRotationOffset

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		            spine.headRotationOffset = constant8
		        endif
                
		        return
		    endif
            
		    RootMotion.FinalIK.IKSolverVR/Spine spine2 = this.spine
		    UnityEngine.Quaternion chestRotationOffset = spine2.chestRotationOffset

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		    spine2.chestRotationOffset = constant14
		    return
		endif
        
		RootMotion.FinalIK.IKSolverVR/Spine spine3 = this.spine
		UnityEngine.Quaternion pelvisRotationOffset = spine3.pelvisRotationOffset

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		spine3.pelvisRotationOffset = constant20
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void AddPlatformMotion(UnityEngine.Vector3 deltaPosition, UnityEngine.Quaternion deltaRotation, UnityEngine.Vector3 platformPivot)
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion = this.locomotion
		System.Single single = deltaPosition.z

		locomotion.AddDeltaPosition()
		System.Single single2 = deltaPosition.z
		System.Single single3 = this.raycastOriginPelvis.z
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion2 = this.locomotion
		this.raycastOriginPelvis.z = single2
		System.Single single4 = platformPivot.z

		locomotion2.AddDeltaRotation()
		RootMotion.FinalIK.IKSolverVR/Spine spine = this.spine
		System.Single single5 = spine.faceDirection.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single6 = vector3.z
		spine.faceDirection.z = single6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void Reset()

		if ( != 0)

		    this.UpdateSolverTransforms()
		    System.Boolean hasLegs = this.hasLegs
		    System.Boolean hasChest = this.hasChest
		    UnityEngine.Quaternion[] readRotations = this.readRotations
		    UnityEngine.Vector3[] readPositions = this.readPositions
		    System.Boolean hasToes = this.hasToes
		    System.Boolean hasShoulders = this.hasShoulders
		    System.Boolean hasNeck = this.hasNeck

		    this.Read(readPositions, readRotations, hasChest, hasNeck, hasShoulders, hasToes, hasLegs) //(Vector3[] positions, Quaternion[] rotations, Boolean hasChest, Boolean hasNeck, Boolean hasShoulders, Boolean hasToes, Boolean hasLegs)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone = this.<rootBone>k__BackingField
		    RootMotion.FinalIK.IKSolverVR/Spine spine = this.spine
		    UnityEngine.Quaternion readRotation = rootBone.readRotation

		    UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		    System.Single single = forward.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single2 = vector3.z
		    spine.faceDirection.z = single2

		    if (this.hasLegs != False)
		        RootMotion.FinalIK.IKSolverVR/Locomotion locomotion = this.locomotion
		        UnityEngine.Quaternion[] readRotations2 = this.readRotations
		        UnityEngine.Vector3[] readPositions2 = this.readPositions

		        locomotion.Reset(readPositions2, readRotations2) //(Vector3[] positions, Quaternion[] rotations)
		        RootMotion.FinalIK.IKSolverVR/Spine spine2 = this.spine

		        RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis = spine2.pelvis
		        System.Single single3 = pelvis.readPosition.z
		        this.raycastOriginPelvis.z = single3
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void StoreDefaultLocalState()
		UnityEngine.Transform[] solverTransforms = this.solverTransforms
		System.Int64 local2 = 1

		while (local2 < solverTransforms.Length)
		    UnityEngine.Transform transform = solverTransforms[local2]
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local5) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Transform[] solverTransforms2 = this.solverTransforms
		        UnityEngine.Vector3[] defaultLocalPositions = this.defaultLocalPositions

		        UnityEngine.Vector3 localPosition = .localPosition
		        System.Single single = localPosition.z
		        defaultLocalPositions[1] = single
		        UnityEngine.Transform[] solverTransforms3 = this.solverTransforms
		        UnityEngine.Quaternion[] defaultLocalRotations = this.defaultLocalRotations

		        UnityEngine.Quaternion localRotation = .localRotation
		         += constant18
		        defaultLocalRotations.x = constant20
		    endif
            
		    UnityEngine.Transform[] solverTransforms4 = this.solverTransforms
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void FixTransforms()

		if ( != 0)

		    if (this.LOD < 2)
		        UnityEngine.Transform[] solverTransforms = this.solverTransforms
		        System.Int64 local2 = 1

		        while (local2 < solverTransforms.Length)
		            UnityEngine.Transform transform = solverTransforms[local2]
		            ulong local5 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local5) //(Object x, Object y)

		            if (boolean != False)

		                if (boolean == True)

		                    if (local2 != 13)
		                    else
		                        System.Boolean local8 = local2 == 13
		                    endif
                            

		                    if (boolean > True)
                                goto INSN_184F72E5F
                            endif

		                    INSN_184F72E5F:
		                    System.Boolean local10 = local2 <= 21

		                    if (local2 == 0)
                                goto INSN_184F72EDF
                            endif
		                    UnityEngine.Transform[] solverTransforms2 = this.solverTransforms
		                    UnityEngine.Vector3[] defaultLocalPositions = this.defaultLocalPositions
		                    System.UInt32 local13 = local2 - 1
		                    UnityEngine.Transform transform2 = solverTransforms2[local2]

		                    transform2.set_localPosition()

		                    INSN_184F72EDF:
		                    UnityEngine.Transform[] solverTransforms3 = this.solverTransforms
		                    UnityEngine.Quaternion[] defaultLocalRotations = this.defaultLocalRotations
		                    System.UInt32 local18 = local2 - 1
		                    UnityEngine.Transform transform3 = solverTransforms3[local2]
		                    local18 += 2
		                    local18 += local18

		                    transform3.set_localRotation()
		                endif
                        
		                UnityEngine.Transform[] solverTransforms4 = this.solverTransforms
		                local2 += 1
		            endwhile
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	RootMotion.FinalIK.IKSolver/Point[] GetPoints()

		UnityEngine.Debug.LogError("GetPoints() is not applicable to IKSolverVR.") //(Object message)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	RootMotion.FinalIK.IKSolver/Point GetPoint(UnityEngine.Transform transform)

		UnityEngine.Debug.LogError("GetPoint is not applicable to IKSolverVR.") //(Object message)
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Boolean IsValid(System.String& message)
		UnityEngine.Transform[] solverTransforms = this.solverTransforms

		if (solverTransforms != 0)

		    if (solverTransforms.Length != 0)
		        RootMotion.FinalIK.IKSolverVR/Arm leftArm = this.leftArm

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		        System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		        if (boolean == False)
		            RootMotion.FinalIK.IKSolverVR/Arm rightArm = this.rightArm

		            UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		            System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		            if (boolean2 == False)
		                RootMotion.FinalIK.IKSolverVR/Arm leftArm2 = this.leftArm

		                UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero

		                System.Boolean boolean3 = UnityEngine.Vector3.op_Equality()

		                if (boolean3 == False)
		                    RootMotion.FinalIK.IKSolverVR/Arm rightArm2 = this.rightArm

		                    UnityEngine.Vector3 zero4 = UnityEngine.Vector3.zero

		                    System.Boolean boolean4 = UnityEngine.Vector3.op_Equality()

		                    if (boolean4 == False)
		                    else
		                        message. = "Right arm 'Palm To Thumb Axis' needs to be set in VRIK. Please select the hand bone, set it to the axis that points from the palm towards the thumb. If the arrow points away from the thumb, axis must be negative."
		                        ulong local31 = 0
		                    endif
                            
		                    return local31
		                endif
                        
		                message. = "Left arm 'Palm To Thumb Axis' needs to be set in VRIK. Please select the hand bone, set it to the axis that points from the palm towards the thumb. If the arrow points away from the thumb, axis must be negative."
		            endif
                    
		            message. = "Right arm 'Wrist To Palm Axis' needs to be set in VRIK. Please select the hand bone, set it to the axis that points from the wrist towards the palm. If the arrow points away from the palm, axis must be negative."
		        endif
                
		        message. = "Left arm 'Wrist To Palm Axis' needs to be set in VRIK. Please select the hand bone, set it to the axis that points from the wrist towards the palm. If the arrow points away from the palm, axis must be negative."
		    endif
            
		    message. = "Trying to initiate IKSolverVR with invalid bone references."
		    ulong local32 = 0
		    return local32
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	UnityEngine.Vector3 GetNormal(UnityEngine.Transform[] transforms)
		ulong local3 = 0

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		ulong local5 = 0
		System.Single single = zero.z

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		ulong local8 = 0
		System.Single single2 = zero2.z

		if (local8 < constant4)

		    UnityEngine.Vector3 position = .position
		    System.Single single3 = position.z
		    local8 += 1
		endif
        

		if (local8 >= constant4)
            goto INSN_184F7326D
        endif

		UnityEngine.Vector3 position2 = .position
		System.Single single4 = position2.z
		local8 += 1

		UnityEngine.Vector3 position3 = .position

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		System.Single single5 = vector3.z

		UnityEngine.Vector3 normalized = .normalized
		System.Single single6 = normalized.z
		local8 += 1

		INSN_184F7326D:
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	UnityEngine.Vector3 GuessWristToPalmAxis(UnityEngine.Transform hand, UnityEngine.Transform forearm)

		UnityEngine.Vector3 position = this.position

		UnityEngine.Vector3 position2 = this.position

		RootMotion.Axis axisToDirection = RootMotion.AxisTools.GetAxisToDirection()
		System.Int32 local12 = axisToDirection.value__

		UnityEngine.Vector3 vector3 = RootMotion.AxisTools.ToVector3()
		System.Single single = vector3.z

		UnityEngine.Quaternion rotation = forearm.rotation

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		  =  * .
		ulong local20 = 0

		if ( > local20)
		endif
        
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	UnityEngine.Vector3 GuessPalmToThumbAxis(UnityEngine.Transform hand, UnityEngine.Transform forearm)

		System.Int32 childCount = forearm.childCount

		if (childCount != 0)
		    ulong local5 = 0

		    System.Int32 childCount2 = forearm.childCount

		    if (local5 < childCount2)

		        UnityEngine.Transform child = forearm.GetChild(local5) //(Int32 index)

		        UnityEngine.Vector3 position = forearm.position

		        UnityEngine.Vector3 position2 = forearm.position
		        local5 += 1
		    endif
            

		    UnityEngine.Vector3 position3 = forearm.position

		    UnityEngine.Vector3 position4 = forearm.position

		    UnityEngine.Transform child2 = forearm.GetChild(local5) //(Int32 index)

		    UnityEngine.Vector3 position5 = forearm.position

		    UnityEngine.Vector3 position6 = forearm.position

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()

		    UnityEngine.Vector3 position7 = forearm.position

		    UnityEngine.Vector3 position8 = forearm.position

		    UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()

		    RootMotion.Axis axisToDirection = RootMotion.AxisTools.GetAxisToDirection()
		    System.Int32 local44 = axisToDirection.value__

		    UnityEngine.Vector3 vector33 = RootMotion.AxisTools.ToVector3()
		    System.Single single = vector33.z

		    UnityEngine.Quaternion rotation = forearm.rotation

		    UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		      =  * .
		    ulong local52 = 0

		    if (local52 <= )
                goto INSN_184F744AD
            endif

		    INSN_184F744AD:
		    this. = single
		    return this
		endif
        

		System.String name = forearm.name

		System.String string = System.String.Concat("Hand ", name, " does not have any fingers, VRIK can not guess the hand bone's orientation. Please assign 'Wrist To Palm Axis' and 'Palm To Thumb Axis' manually for both arms in VRIK settings.") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogWarning(string, forearm) //(Object message, Object context)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z
		this. = single2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	static UnityEngine.Keyframe[] GetSineKeyframes(System.Single mag)
		UnityEngine.Keyframe[] local1 = new UnityEngine.Keyframe[3]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return local1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void UpdateSolverTransforms()
		UnityEngine.Transform[] solverTransforms = this.solverTransforms
		ulong local2 = 0

		while (local2 < solverTransforms.Length)
		    UnityEngine.Transform transform = solverTransforms[local2]
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local5) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Transform[] solverTransforms2 = this.solverTransforms
		        UnityEngine.Vector3[] readPositions = this.readPositions
		        UnityEngine.Transform transform2 = solverTransforms2[local2]

		        UnityEngine.Vector3 position = .position
		        System.Int32 0 = 0
		        System.Single single = position.z
		        readPositions[1] = single
		        UnityEngine.Transform[] solverTransforms3 = this.solverTransforms
		        UnityEngine.Quaternion[] readRotations = this.readRotations
		        UnityEngine.Transform transform3 = solverTransforms3[local2]

		        UnityEngine.Quaternion rotation = .rotation
		        System.Int32 2 = 2
		         += 2
		        readRotations.x = constant21
		    endif
            
		    UnityEngine.Transform[] solverTransforms4 = this.solverTransforms
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void OnInitiate()

		this.UpdateSolverTransforms()
		System.Boolean hasLegs = this.hasLegs
		System.Boolean hasChest = this.hasChest
		UnityEngine.Quaternion[] readRotations = this.readRotations
		UnityEngine.Vector3[] readPositions = this.readPositions
		System.Boolean hasToes = this.hasToes
		System.Boolean hasShoulders = this.hasShoulders
		System.Boolean hasNeck = this.hasNeck

		this.Read(readPositions, readRotations, hasChest, hasNeck, hasShoulders, hasToes, hasLegs) //(Vector3[] positions, Quaternion[] rotations, Boolean hasChest, Boolean hasNeck, Boolean hasShoulders, Boolean hasToes, Boolean hasLegs)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void OnUpdate()
		System.Single iKPositionWeight = this.IKPositionWeight
		ulong local2 = 0

		if (iKPositionWeight > local2)
		    System.Int32 int32 = this.LOD
		    RootMotion.FinalIK.IKSolverVR/Locomotion locomotion = this.locomotion
		    System.Single weight = locomotion.weight

		    if (weight > local2)
		        RootMotion.FinalIK.IKSolverVR/Spine spine = this.spine
		        UnityEngine.Transform root = this.root
		        UnityEngine.Transform headTarget = spine.headTarget

		        UnityEngine.Vector3 position = this.position
		        UnityEngine.Transform root2 = this.root

		        UnityEngine.Vector3 position2 = this.position
		        RootMotion.FinalIK.IKSolverVR/Spine spine2 = this.spine
		        UnityEngine.Transform headTarget2 = spine2.headTarget

		        UnityEngine.Vector3 position3 = this.position

		        root.set_position()
		        RootMotion.FinalIK.IKSolverVR/Spine spine3 = this.spine
		        UnityEngine.Transform headTarget3 = spine3.headTarget

		        UnityEngine.Quaternion rotation = root.rotation
		        RootMotion.FinalIK.IKSolverVR/Spine spine4 = this.spine

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        UnityEngine.Transform root3 = this.root

		        UnityEngine.Vector3 up = spine4.up

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.LookRotation()

		        root3.set_rotation()
		          = root3.
		        ulong local43 = 0

		        if (root3 != quaternion2)

		            if (root3 == 2)
		                RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone = this.<rootBone>k__BackingField
		                RootMotion.FinalIK.IKSolverVR/Spine spine5 = this.spine

		                UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward

		                UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		                System.Single single = vector32.z
		                spine5.faceDirection.z = single

		                if (this.hasLegs != local43)
		                    RootMotion.FinalIK.IKSolverVR/Locomotion locomotion2 = this.locomotion
		                    System.Single weight2 = locomotion2.weight

		                    if (weight2 > local2)
		                        RootMotion.FinalIK.IKSolverVR/Spine spine6 = this.spine
		                        UnityEngine.Transform root4 = this.root
		                        UnityEngine.Transform headTarget4 = spine6.headTarget

		                        UnityEngine.Vector3 position4 = root3.position
		                        UnityEngine.Transform root5 = this.root

		                        UnityEngine.Vector3 position5 = root3.position
		                        RootMotion.FinalIK.IKSolverVR/Spine spine7 = this.spine
		                        UnityEngine.Transform headTarget5 = spine7.headTarget

		                        UnityEngine.Vector3 position6 = root3.position

		                        root4.set_position()
		                        RootMotion.FinalIK.IKSolverVR/Spine spine8 = this.spine
		                        UnityEngine.Transform root6 = this.root

		                        UnityEngine.Vector3 up2 = root4.up

		                        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.LookRotation()

		                        root6.set_rotation()

		                        this.UpdateSolverTransforms()
		                        System.Boolean hasLegs = this.hasLegs
		                        System.Boolean hasChest = this.hasChest
		                        UnityEngine.Quaternion[] readRotations = this.readRotations
		                        UnityEngine.Vector3[] readPositions = this.readPositions
		                        System.Boolean hasToes = this.hasToes
		                        System.Boolean hasShoulders = this.hasShoulders
		                        System.Boolean hasNeck = this.hasNeck

		                        this.Read(readPositions, readRotations, hasChest, hasNeck, hasShoulders, hasToes, hasLegs) //(Vector3[] positions, Quaternion[] rotations, Boolean hasChest, Boolean hasNeck, Boolean hasShoulders, Boolean hasToes, Boolean hasLegs)
		                        RootMotion.FinalIK.IKSolverVR/Locomotion locomotion3 = this.locomotion
		                        UnityEngine.Quaternion[] readRotations2 = this.readRotations
		                        UnityEngine.Vector3[] readPositions2 = this.readPositions

		                        locomotion3.Reset(readPositions2, readRotations2) //(Vector3[] positions, Quaternion[] rotations)
		                    endif
                            
		                    RootMotion.FinalIK.IKSolverVR/Spine spine9 = this.spine

		                    RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis = spine9.pelvis
		                    System.Single single2 = pelvis.readPosition.z
		                    this.raycastOriginPelvis.z = single2

		                    if (local43 != 0)
                                goto INSN_184F74FE9
                            endif
		                endif
                        

		                this.UpdateSolverTransforms()
		                System.Boolean hasLegs2 = this.hasLegs
		                System.Boolean hasChest2 = this.hasChest
		                UnityEngine.Quaternion[] readRotations3 = this.readRotations
		                UnityEngine.Vector3[] readPositions3 = this.readPositions
		                System.Boolean hasToes2 = this.hasToes
		                System.Boolean hasShoulders2 = this.hasShoulders
		                System.Boolean hasNeck2 = this.hasNeck

		                this.Read(readPositions3, readRotations3, hasChest2, hasNeck2, hasShoulders2, hasToes2, hasLegs2) //(Vector3[] positions, Quaternion[] rotations, Boolean hasChest, Boolean hasNeck, Boolean hasShoulders, Boolean hasToes, Boolean hasLegs)

		                INSN_184F74FE9:

		                this.Solve()

		                this.Write()

		                this.WriteTransforms()
		            endif
                    
		            System.Int32 int322 = this.LOD
		            this.lastLOD = int322
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void WriteTransforms()
		UnityEngine.Transform[] solverTransforms = this.solverTransforms
		ulong local2 = 0

		while (local2 < solverTransforms.Length)
		    UnityEngine.Transform transform = solverTransforms[local2]
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local5) //(Object x, Object y)

		    if (boolean != False)
		        System.Int32 -8 = 4294967288

		        if (-8 == 0xFFFFFFFA)

		            if (local2 != 13)
		            else
		                System.Boolean local8 = local2 == 13
		            endif
                    
		            System.Int32 -15 = 4294967281

		            if (-15 > 2)
                        goto INSN_184F77A3C
                    endif

		            INSN_184F77A3C:
		            System.Boolean local10 = local2 <= 21
		            System.Int32 int32 = this.LOD

		            if (local2 >= 2)
                        goto INSN_184F77B24
                    endif
		            UnityEngine.Transform[] solverTransforms2 = this.solverTransforms
		            UnityEngine.Transform transform2 = solverTransforms2[local2]

		            UnityEngine.Vector3 position = transform.position
		            UnityEngine.Vector3[] solvedPositions = this.solvedPositions
		            System.Int32 0 = 0
		            System.Single single = position.z

		            UnityEngine.Vector3 vector3 = RootMotion.V3Tools.Lerp()
		            System.Single single2 = vector3.z

		            transform2.set_position()
		            ulong local24 = 0

		            INSN_184F77B24:

		            if (local24 == 0)
                        goto INSN_184F77D81
                    endif
		            UnityEngine.Transform[] solverTransforms3 = this.solverTransforms
		            UnityEngine.Transform transform3 = solverTransforms3[local2]

		            UnityEngine.Vector3 position2 = transform2.position
		            UnityEngine.Vector3[] solvedPositions2 = this.solvedPositions
		            System.Int32 0 = 0
		            System.Single single3 = position2.z

		            UnityEngine.Vector3 vector32 = RootMotion.V3Tools.Lerp()
		            System.Single single4 = vector32.z

		            transform3.set_position()

		            UnityEngine.Vector3 localPosition = transform3.localPosition
		            UnityEngine.Transform[] solverTransforms4 = this.solverTransforms
		            UnityEngine.Transform transform4 = solverTransforms4[local2]

		            UnityEngine.Vector3 position3 = transform3.position
		            UnityEngine.Vector3[] solvedPositions3 = this.solvedPositions
		            System.Int32 0 = 0

		            UnityEngine.Vector3 vector33 = RootMotion.V3Tools.Lerp()

		            transform4.position = solvedPositions3
		            UnityEngine.Transform[] solverTransforms5 = this.solverTransforms
		            UnityEngine.Transform transform5 = solverTransforms5[local2]

		            UnityEngine.Vector3 localPosition2 = transform4.localPosition

		            UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Project()

		            transform5.set_localPosition()

		            INSN_184F77D81:
		            UnityEngine.Transform[] solverTransforms6 = this.solverTransforms
		            UnityEngine.Transform transform6 = solverTransforms6[local2]

		            UnityEngine.Quaternion rotation = transform5.rotation
		            UnityEngine.Quaternion[] solvedRotations = this.solvedRotations
		            System.Int32 2 = 2
		             += 2

		            UnityEngine.Quaternion quaternion = RootMotion.QuaTools.Lerp()

		            transform6.rotation = solvedRotations
		        endif
                
		        UnityEngine.Transform[] solverTransforms7 = this.solverTransforms
		        local2 += 1
		    endwhile
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void Read(UnityEngine.Vector3[] positions, UnityEngine.Quaternion[] rotations, System.Boolean hasChest, System.Boolean hasNeck, System.Boolean hasShoulders, System.Boolean hasToes, System.Boolean hasLegs)

		if (VirtualBone != 0)
		    UnityEngine.Quaternion local8 = rotations[0]
		    UnityEngine.Vector3 local9 = positions[1]

		    .Read()
		else
		    UnityEngine.Vector3 local11 = positions[1]
		    UnityEngine.Quaternion local12 = rotations[0]
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		    virtualBone..ctor()
		    this.<rootBone>k__BackingField = virtualBone
		endif
        
		RootMotion.FinalIK.IKSolverVR/Spine spine = this.spine
		ulong local16 = 0

		spine.Read()
		RootMotion.FinalIK.IKSolverVR/Arm leftArm = this.leftArm

		leftArm.Read()
		RootMotion.FinalIK.IKSolverVR/Arm rightArm = this.rightArm

		rightArm.Read()

		if (constant22 == 0)
            goto INSN_184F7533F
        endif
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg = this.leftLeg

		leftLeg.Read()
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg = this.rightLeg

		rightLeg.Read()

		INSN_184F7533F:
		ulong local52 = 0
		ulong local53 = 0

		while (local53 < rotations.Length)
		    UnityEngine.Vector3[] solvedPositions = this.solvedPositions
		    System.Int32 0 = 0
		    UnityEngine.Vector3 local55 = positions[hasChest]
		    hasChest. = local55
		    System.Int32 2 = 2
		    UnityEngine.Quaternion[] solvedRotations = this.solvedRotations
		     += 2
		    local52 += 1
		    solvedRotations.x = 
		    local53 = local52
		endwhile
        

		if ( != 0)
            goto INSN_184F75612
        endif

		if (constant22 == 0)
            goto INSN_184F7548A
        endif
		System.Int64 local57 = 2
		RootMotion.FinalIK.IKSolverVR/Leg[] local58 = new RootMotion.FinalIK.IKSolverVR/Leg[2]
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg2 = this.leftLeg

		if (leftLeg2 == 0)
            goto INSN_184F75422
        endif

		if (local58 == 0)
            goto INSN_184F756CF
        endif

		INSN_184F75422:
		local58[0] = leftLeg2
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg2 = this.rightLeg

		if (rightLeg2 == 0)
            goto INSN_184F7545F
        endif

		if (local58 == 0)
            goto INSN_184F756EF
        endif

		INSN_184F7545F:
		local58[1] = rightLeg2
		this.legs = local58

		INSN_184F7548A:
		System.Int64 local61 = 2
		RootMotion.FinalIK.IKSolverVR/Arm[] local62 = new RootMotion.FinalIK.IKSolverVR/Arm[2]
		RootMotion.FinalIK.IKSolverVR/Arm leftArm2 = this.leftArm

		if (leftArm2 == 0)
            goto INSN_184F754CB
        endif

		if (local62 == 0)
            goto INSN_184F7570F
        endif

		INSN_184F754CB:
		local62[0] = leftArm2
		RootMotion.FinalIK.IKSolverVR/Arm rightArm2 = this.rightArm

		if (rightArm2 == 0)
            goto INSN_184F75508
        endif

		if (local62 == 0)
            goto INSN_184F7572F
        endif

		INSN_184F75508:
		local62[1] = rightArm2
		this.arms = local62

		if (constant22 == 0)
            goto INSN_184F75560
        endif
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion = this.locomotion

		locomotion.Initiate()

		INSN_184F75560:
		RootMotion.FinalIK.IKSolverVR/Spine spine2 = this.spine

		RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis = spine2.pelvis
		RootMotion.FinalIK.IKSolverVR/Spine spine3 = this.spine
		System.Single single = pelvis.readPosition.z
		this.raycastOriginPelvis.z = single
		UnityEngine.Quaternion[] readRotations = this.readRotations
		UnityEngine.Quaternion local73 = readRotations[0]

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single2 = forward.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.z
		spine3.faceDirection.z = single3

		INSN_184F75612:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void Solve()
		RootMotion.FinalIK.IKSolverVR/Spine spine = this.spine
		ulong local3 = 0
		System.Int32 int32 = this.LOD
		ulong local5 = 0
		spine.LOD = int32
		RootMotion.FinalIK.IKSolverVR/Arm[] arms = this.arms
		System.Int32 length = arms.Length

		if (local5 < length)
		    RootMotion.FinalIK.IKSolverVR/Arm arm = arms[local5]
		    System.Int32 int322 = this.LOD
		    local5 += 1
		    arm.LOD = int322
		endif
        

		if (this.hasLegs == local5)
            goto INSN_184F75DC0
        endif
		RootMotion.FinalIK.IKSolverVR/Leg[] legs = this.legs
		System.Int32 length2 = legs.Length

		if (local5 >= length2)
            goto INSN_184F75DC0
        endif
		RootMotion.FinalIK.IKSolverVR/Leg leg = legs[local5]
		System.Int32 int323 = this.LOD
		local5 += 1
		leg.LOD = int323

		INSN_184F75DC0:
		RootMotion.FinalIK.IKSolverVR/Spine spine2 = this.spine

		spine2.PreSolve()
		RootMotion.FinalIK.IKSolverVR/Arm[] arms2 = this.arms
		System.Int32 length3 = arms2.Length

		if (local5 >= length3)
            goto INSN_184F75E2B
        endif
		RootMotion.FinalIK.IKSolverVR/Arm arm2 = arms2[local5]

		arm2.PreSolve()
		local5 += 1

		INSN_184F75E2B:

		if (this.hasLegs == local5)
            goto INSN_184F75E7C
        endif
		RootMotion.FinalIK.IKSolverVR/Leg[] legs2 = this.legs
		System.Int32 length4 = legs2.Length

		if (local5 >= length4)
            goto INSN_184F75E7C
        endif
		RootMotion.FinalIK.IKSolverVR/Leg leg2 = legs2[local5]

		leg2.PreSolve()
		local5 += 1

		INSN_184F75E7C:
		RootMotion.FinalIK.IKSolverVR/Arm[] arms3 = this.arms
		System.Int32 length5 = arms3.Length

		if (local5 >= length5)
            goto INSN_184F75EC7
        endif
		RootMotion.FinalIK.IKSolverVR/Arm arm3 = arms3[local5]

		arm3.ApplyOffsets()
		local5 += 1

		INSN_184F75EC7:
		RootMotion.FinalIK.IKSolverVR/Spine spine3 = this.spine
		 += 424
		//UNKNOWN CLASS OFFSET READ HERE
		RootMotion.FinalIK.IKSolverVR/Spine spine4 = this.spine
		RootMotion.FinalIK.IKSolverVR/Arm[] arms4 = this.arms
		RootMotion.FinalIK.IKSolverVR/Leg[] legs3 = this.legs
		RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone = this.<rootBone>k__BackingField

		spine4.Solve(rootBone, legs3, arms4) //(VirtualBone rootBone, Leg[] legs, Arm[] arms)
		System.Boolean hasLegs = this.hasLegs

		if (hasLegs == False)
            goto INSN_184F75F5D
        endif
		RootMotion.FinalIK.IKSolverVR/Spine spine5 = this.spine
		System.Single pelvisPositionWeight = spine5.pelvisPositionWeight

		if (pelvisPositionWeight <= local3)
            goto INSN_184F75F5D
        endif

		if (this.plantFeet == local5)
            goto INSN_184F75F5D
        endif
		UnityEngine.Transform root = this.root
		ulong local34 = 0

		RootMotion.Warning.Log("If VRIK 'Pelvis Position Weight' is > 0, 'Plant Feet' should be disabled to improve performance and stability.", root, local34) //(String message, Transform context, Boolean logInEditMode)
		System.Boolean hasLegs2 = this.hasLegs

		INSN_184F75F5D:

		if (hasLegs2 == False)
            goto INSN_184F76FA1
        endif
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion = this.locomotion
		System.Single weight = locomotion.weight

		if (weight <= local3)
            goto INSN_184F76C97
        endif

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion2 = this.locomotion
		System.Int32 supportLegIndex = this.supportLegIndex
		RootMotion.FinalIK.IKSolverVR/Arm rightArm = this.rightArm
		RootMotion.FinalIK.IKSolverVR/Arm leftArm = this.leftArm
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg = this.rightLeg

		locomotion2.Solve()
		UnityEngine.Transform root2 = this.root

		UnityEngine.Vector3 up = locomotion2.up
		UnityEngine.Transform root3 = this.root

		UnityEngine.Vector3 up2 = locomotion2.up
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg = this.leftLeg

		RootMotion.FinalIK.IKSolverVR/VirtualBone lastBone = leftLeg.lastBone
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg2 = this.leftLeg
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion3 = this.locomotion
		leftLeg.footPositionOffset.z = locomotion3
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg2 = this.rightLeg

		RootMotion.FinalIK.IKSolverVR/VirtualBone lastBone2 = rightLeg2.lastBone
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg3 = this.rightLeg
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion4 = this.locomotion
		local78 = local81
		local81 = local78
		rightLeg2.footPositionOffset.z = locomotion4
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg3 = this.leftLeg
		UnityEngine.Transform root4 = this.root

		UnityEngine.Vector3 up3 = rightLeg2.up
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion5 = this.locomotion
		local78 = local89
		local81 = local89
		local89 = local78
		leftLeg3.heelPositionOffset.z = locomotion5
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg4 = this.rightLeg
		UnityEngine.Transform root5 = this.root

		UnityEngine.Vector3 up4 = rightLeg2.up
		local78 = local89
		local81 = local89
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion6 = this.locomotion
		local97 = local81
		rightLeg4.heelPositionOffset.z = locomotion6
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg4 = this.leftLeg

		RootMotion.FinalIK.IKSolverVR/VirtualBone lastBone3 = leftLeg4.lastBone

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg5 = this.rightLeg

		RootMotion.FinalIK.IKSolverVR/VirtualBone lastBone4 = rightLeg5.lastBone

		UnityEngine.Quaternion quaternion2 = RootMotion.QuaTools.FromToRotation()

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg5 = this.leftLeg
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion7 = this.locomotion
		System.Single local114 =  * this.IKPositionWeight
		System.Single local115 = local114 * locomotion7.weight

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()

		UnityEngine.Quaternion identity4 = UnityEngine.Quaternion.identity
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg6 = this.rightLeg
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion8 = this.locomotion
		System.Single local121 =  * this.IKPositionWeight
		System.Single local122 = local121 * locomotion8.weight

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Lerp()
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg6 = this.leftLeg

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()
		leftLeg6.footRotationOffset = constant68
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg7 = this.rightLeg

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.op_Multiply()
		rightLeg7.footRotationOffset = constant70
		RootMotion.FinalIK.IKSolverVR/Leg leftLeg7 = this.leftLeg
		RootMotion.FinalIK.IKSolverVR/Leg rightLeg8 = this.rightLeg

		System.Single single = UnityEngine.Mathf.Clamp01(0.5) //(Single value)
		local122 = single
		RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone2 = this.<rootBone>k__BackingField
		UnityEngine.Transform root6 = this.root
		System.Single single2 = rootBone2.solverPosition.z

		UnityEngine.Vector3 up5 = rightLeg8.up

		UnityEngine.Vector3 vector3 = RootMotion.V3Tools.PointToPlane()
		RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone3 = this.<rootBone>k__BackingField
		ulong local149 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion9 = this.locomotion
		System.Single weight2 = locomotion9.weight
		ulong local155 = 0

		System.Single deltaTime2 = UnityEngine.Time.deltaTime
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion10 = this.locomotion
		System.Single local158 = deltaTime2 * locomotion10.rootSpeed
		System.Single local160 = local158 * locomotion10.weight

		System.Single single3 = UnityEngine.Mathf.Clamp01(local160) //(Single value)
		local122 = single3
		single3 = weight2
		RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone4 = this.<rootBone>k__BackingField
		rootBone4.solverPosition.z = locomotion10
		RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone5 = this.<rootBone>k__BackingField
		ulong local166 = 0

		System.Single deltaTime3 = UnityEngine.Time.deltaTime
		UnityEngine.Transform root7 = this.root
		this.rootVelocity.z = single2

		UnityEngine.Vector3 up6 = local166.up

		UnityEngine.Vector3 vector32 = RootMotion.V3Tools.ExtractVertical()
		System.Single single4 = this.rootVelocity.z
		UnityEngine.Transform root8 = this.root
		this.rootVelocity.z = single4

		UnityEngine.Vector3 up7 = local166.up
		System.Single single5 = up7.z
		ulong local180 = 0

		System.Single deltaTime4 = UnityEngine.Time.deltaTime
		System.Single local182 = deltaTime4 * 3

		System.Single single6 = UnityEngine.Mathf.Clamp01(local182) //(Single value)
		local81 = weight2
		  = weight2 * .
		single6 = local81
		this.bodyOffset.z = single5

		UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion11 = this.locomotion
		System.Single single7 = zero3.z
		System.Single single8 = this.bodyOffset.z
		System.Single weight3 = locomotion11.weight

		System.Single single9 = UnityEngine.Mathf.Clamp01(weight3) //(Single value)
		local81 = weight2
		single9 = local81
		this.bodyOffset.z = single7
		System.Boolean hasLegs3 = this.hasLegs

		INSN_184F76C97:

		if (hasLegs3 == False)
            goto INSN_184F76FA1
        endif
		RootMotion.FinalIK.IKSolverVR/Leg[] legs4 = this.legs
		System.Int32 length6 = legs4.Length

		if (local5 >= length6)
            goto INSN_184F76CEA
        endif
		RootMotion.FinalIK.IKSolverVR/Leg leg3 = legs4[local5]

		leg3.ApplyOffsets()
		local5 += 1

		INSN_184F76CEA:

		if (this.plantFeet == local5)
            goto INSN_184F76E5A
        endif
		RootMotion.FinalIK.IKSolverVR/Spine spine6 = this.spine
		System.Single single10 = this.bodyOffset.z

		spine6.InverseTranslateToHead()
		RootMotion.FinalIK.IKSolverVR/Leg[] legs5 = this.legs

		if (local5 < legs5.Length)
		    RootMotion.FinalIK.IKSolverVR/Spine spine7 = this.spine
		    RootMotion.FinalIK.IKSolverVR/Leg leg4 = legs5[local5]

		    RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis = spine7.pelvis
		    RootMotion.FinalIK.IKSolverVR/Spine spine8 = this.spine

		    RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis2 = spine8.pelvis

		    leg4.TranslateRoot()
		    local5 += 1
		endwhile
        
		goto INSN_184F77483
        
		RootMotion.FinalIK.IKSolverVR/Leg[] legs6 = this.legs

		if (local5 < legs6.Length)
		    RootMotion.FinalIK.IKSolverVR/Leg leg5 = legs6[local5]
		    System.Boolean local215 = local5 == 0

		    leg5.Solve(local215) //(Boolean stretch)
		    local5 += 1
		endwhile
        
		goto INSN_184F77483
        
		local5 += 1

		INSN_184F76E5A:
		RootMotion.FinalIK.IKSolverVR/Spine spine9 = this.spine
		System.Single single11 = this.bodyOffset.z
		ulong local220 = 0

		spine9.InverseTranslateToHead()
		RootMotion.FinalIK.IKSolverVR/Leg[] legs7 = this.legs
		System.Int32 length7 = legs7.Length

		if (local5 >= length7)
            goto INSN_184F76F5B
        endif
		RootMotion.FinalIK.IKSolverVR/Spine spine10 = this.spine
		RootMotion.FinalIK.IKSolverVR/Leg leg6 = legs7[local5]

		RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis3 = spine10.pelvis
		RootMotion.FinalIK.IKSolverVR/Spine spine11 = this.spine
		ulong local231 = 0

		RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis4 = spine11.pelvis

		leg6.TranslateRoot(local231, local220) //(Vector3 newRootPos, Quaternion newRootRot)
		local5 += 1

		INSN_184F76F5B:
		RootMotion.FinalIK.IKSolverVR/Leg[] legs8 = this.legs
		System.Int32 length8 = legs8.Length

		if (local5 >= length8)
            goto INSN_184F76FEE
        endif
		RootMotion.FinalIK.IKSolverVR/Leg leg7 = legs8[local5]
		System.Int64 local239 = 1

		leg7.Solve(local239) //(Boolean stretch)
		local5 += 1

		INSN_184F76FA1:
		RootMotion.FinalIK.IKSolverVR/Spine spine12 = this.spine
		ulong local243 = 0

		INSN_184F76FEE:
		RootMotion.FinalIK.IKSolverVR/Arm[] arms5 = this.arms

		if (local5 >= arms5.Length)
            goto INSN_184F770BA
        endif
		RootMotion.FinalIK.IKSolverVR/Arm arm4 = arms5[local5]
		RootMotion.FinalIK.IKSolverVR/Spine spine13 = this.spine

		RootMotion.FinalIK.IKSolverVR/VirtualBone chest = spine13.chest
		RootMotion.FinalIK.IKSolverVR/Spine spine14 = this.spine
		ulong local251 = 0

		RootMotion.FinalIK.IKSolverVR/VirtualBone chest2 = spine14.chest

		arm4.TranslateRoot(local251, local243) //(Vector3 newRootPos, Quaternion newRootRot)
		RootMotion.FinalIK.IKSolverVR/Arm[] arms6 = this.arms
		local5 += 1

		INSN_184F770BA:

		if (local5 >= arms6.Length)
            goto INSN_184F7711D
        endif
		RootMotion.FinalIK.IKSolverVR/Arm arm5 = arms6[local5]
		System.Boolean local257 = local5 == 0

		arm5.Solve(local257) //(Boolean isLeft)
		RootMotion.FinalIK.IKSolverVR/Arm[] arms7 = this.arms
		local5 += 1

		if (arms7 != 0)
            goto INSN_184F770D0
        endif

		INSN_184F7711D:
		RootMotion.FinalIK.IKSolverVR/Spine spine15 = this.spine

		spine15.ResetOffsets()

		if (this.hasLegs == local5)
            goto INSN_184F7718E
        endif
		RootMotion.FinalIK.IKSolverVR/Leg[] legs9 = this.legs
		System.Int32 length9 = legs9.Length

		if (local5 >= length9)
            goto INSN_184F7718E
        endif
		RootMotion.FinalIK.IKSolverVR/Leg leg8 = legs9[local5]

		leg8.ResetOffsets()
		local5 += 1

		INSN_184F7718E:
		RootMotion.FinalIK.IKSolverVR/Arm[] arms8 = this.arms
		System.Int32 length10 = arms8.Length

		if (local5 >= length10)
            goto INSN_184F771D9
        endif
		RootMotion.FinalIK.IKSolverVR/Arm arm6 = arms8[local5]

		arm6.ResetOffsets()
		local5 += 1

		INSN_184F771D9:

		if (this.hasLegs == local5)
            goto INSN_184F772CD
        endif
		RootMotion.FinalIK.IKSolverVR/Spine spine16 = this.spine

		UnityEngine.Vector3 pelvisOffset = local5.GetPelvisOffset()
		System.Single single12 = pelvisOffset.z
		spine16.pelvisPositionOffset.z = single12
		RootMotion.FinalIK.IKSolverVR/Spine spine17 = this.spine
		System.Single single13 = spine17.chestPositionOffset.z
		spine17.chestPositionOffset.z = single13

		INSN_184F772CD:

		this.Write()

		if (this.hasLegs == local5)
            goto INSN_184F77405
        endif
		RootMotion.FinalIK.IKSolverVR/Leg[] legs10 = this.legs
		this.supportLegIndex = 4294967295

		if (local5 >= legs10.Length)
            goto INSN_184F77405
        endif
		RootMotion.FinalIK.IKSolverVR/Leg leg9 = legs10[local5]

		RootMotion.FinalIK.IKSolverVR/VirtualBone lastBone5 = leg9.lastBone
		RootMotion.FinalIK.IKSolverVR/Leg[] legs11 = this.legs
		RootMotion.FinalIK.IKSolverVR/Leg leg10 = legs11[local5]
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = leg10.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local283 = bones[0]
		this.supportLegIndex = local5
		local5 += 1

		if (legs11 != 0)
            goto INSN_184F77310
        endif

		INSN_184F77405:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	UnityEngine.Vector3 GetPosition(System.Int32 index)
		  = index.
		this. = il2cppMethodInfo
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	UnityEngine.Quaternion GetRotation(System.Int32 index)
		  = index.
		il2cppMethodInfo += il2cppMethodInfo
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_rootBone()
		RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone = this.<rootBone>k__BackingField
		return rootBone



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void set_rootBone(RootMotion.FinalIK.IKSolverVR/VirtualBone value)
		this.<rootBone>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void Write()
		RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone = this.<rootBone>k__BackingField
		UnityEngine.Vector3[] solvedPositions = this.solvedPositions
		System.Single single = rootBone.solverPosition.z
		solvedPositions[1] = single
		RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone2 = this.<rootBone>k__BackingField
		UnityEngine.Quaternion[] solvedRotations = this.solvedRotations
		UnityEngine.Quaternion solverRotation = rootBone2.solverRotation
		solvedRotations[0] = solverRotation
		RootMotion.FinalIK.IKSolverVR/Spine spine = this.spine

		spine.Write()
		ulong local8 = 0

		if (this.hasLegs != local8)
		    RootMotion.FinalIK.IKSolverVR/Leg[] legs = this.legs
		    System.Int32 length = legs.Length

		    if (local8 < length)
		        RootMotion.FinalIK.IKSolverVR/Leg leg = legs[local8]

		        leg.Write()
		        local8 += 1
		    endif
            
		    RootMotion.FinalIK.IKSolverVR/Arm[] arms = this.arms
		    System.Int32 length2 = arms.Length

		    if (local8 >= length2)
                goto INSN_184F7808C
            endif
		    RootMotion.FinalIK.IKSolverVR/Arm arm = arms[local8]

		    arm.Write()
		    local8 += 1

		    INSN_184F7808C:
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	UnityEngine.Vector3 GetPelvisOffset()
		ulong local1 = 0
		ulong local2 = 0

		if (local2 < )
		      = local1.

		    [instruction error - managed method being called is null]

		    if (local1 != -1)

		        RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis = this.pelvis
		        System.Single single = pelvis.solverPosition.y

		        RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis2 = this.pelvis
		        System.Single single2 = pelvis2.readPosition.z

		        RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis3 = this.pelvis
		        System.Single single3 = pelvis3.solverPosition.y
		          = pelvis3.

		        if (local2 < )

		            System.Single magnitude = .magnitude
		              = pelvis3.

		            System.Int32 int32 = UnityEngine.LayerMask.op_Implicit(local1) //(LayerMask mask)
		            ulong local18 = 0

		            System.Boolean boolean = UnityEngine.Physics.SphereCast()

		            if (boolean == False)
                        goto INSN_184F73682
                    endif

		            UnityEngine.Vector3 normalized = local1.normalized

		            [instruction error - managed method being called is null]
		            single2 = magnitude
		              = single2 * .
		            single3 = magnitude
		            single3 = magnitude
		        else

		            System.Single magnitude2 = .magnitude
		              = pelvis3.

		            System.Int32 int322 = UnityEngine.LayerMask.op_Implicit(local1) //(LayerMask mask)
		            System.Single local28 = magnitude2 * 1.1
		            ulong local29 = 0

		            System.Boolean boolean2 = UnityEngine.Physics.Raycast()

		            if (boolean2 == False)
                        goto INSN_184F73682
                    endif

		            [instruction error - managed method being called is null]
		              = boolean2.
		            single3 = magnitude2
		        endif
                

		        INSN_184F73682:

		        RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis4 = .pelvis
		        System.Single single4 = pelvis4.solverPosition.z
		        magnitude2 = single4
		        local28 = single
		          = single4.

		        if (local2 >= single3)
                    goto INSN_184F737DE
                endif

		        System.Single magnitude3 = .magnitude
		          = single4.

		        System.Int32 int323 = UnityEngine.LayerMask.op_Implicit(local1) //(LayerMask mask)
		        single = single3

		        System.Boolean boolean3 = UnityEngine.Physics.SphereCast()

		        if (boolean3 == False)
                    goto INSN_184F7386F
                endif

		        UnityEngine.Vector3 normalized2 = .normalized
		        System.Single single5 = normalized2.z

		        [instruction error - managed method being called is null]
		        single4 = magnitude3
		          = single4 * .
		        single = magnitude3

		        INSN_184F737DE:

		        System.Single magnitude4 = .magnitude
		        single3 = magnitude4
		          = single5.

		        System.Int32 int324 = UnityEngine.LayerMask.op_Implicit(local1) //(LayerMask mask)
		        local28 = single3

		        System.Boolean boolean4 = UnityEngine.Physics.Raycast()

		        if (boolean4 == False)
                    goto INSN_184F7386F
                endif

		        [instruction error - managed method being called is null]
		          = boolean4.
		        single = magnitude4

		        INSN_184F7386F:

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        ulong local52 = 0
		        System.Single single6 = zero.z

		        System.Single deltaTime = UnityEngine.Time.deltaTime
		        System.Single local55 = deltaTime * 3

		        System.Single single7 = UnityEngine.Mathf.Clamp01(local55) //(Single value)
		        single7 = local28
		        il2cppMethodInfo. = single6

		        UnityEngine.Vector3 vector3 = UnityEngine.Vector3.ClampMagnitude()

		        RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis5 = .pelvis

		        RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis6 = .pelvis
		        System.Single single8 = pelvis6.solverPosition.z
		        ulong local67 = 0

		        System.Single deltaTime2 = UnityEngine.Time.deltaTime
		        System.Single local69 = deltaTime2 * 15

		        System.Single single9 = UnityEngine.Mathf.Clamp01(local69) //(Single value)
		        single = local28
		        single9 = single2
		        il2cppMethodInfo. = single8
		        this. = single8
		        return this
		    endif
            

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR
	System.Void .ctor()
		ulong local1 = 0
		UnityEngine.Transform[] local2 = new UnityEngine.Transform[local1]
		this.solverTransforms = local2
		ulong local3 = 0
		UnityEngine.Vector3[] local4 = new UnityEngine.Vector3[local3]
		this.readPositions = local4
		ulong local5 = 0
		UnityEngine.Quaternion[] local6 = new UnityEngine.Quaternion[local5]
		this.readRotations = local6
		UnityEngine.Vector3[] local7 = new UnityEngine.Vector3[22]
		this.solvedPositions = local7
		UnityEngine.Quaternion[] local8 = new UnityEngine.Quaternion[22]
		this.solvedRotations = local8
		UnityEngine.Quaternion[] local9 = new UnityEngine.Quaternion[21]
		this.defaultLocalRotations = local9
		UnityEngine.Vector3[] local10 = new UnityEngine.Vector3[21]
		this.defaultLocalPositions = local10
		this.plantFeet = True
		RootMotion.FinalIK.IKSolverVR/Spine spine = new RootMotion.FinalIK.IKSolverVR/Spine()

		spine..ctor()
		this.spine = spine
		RootMotion.FinalIK.IKSolverVR/Arm arm = new RootMotion.FinalIK.IKSolverVR/Arm()

		arm..ctor()
		this.leftArm = arm
		RootMotion.FinalIK.IKSolverVR/Arm arm2 = new RootMotion.FinalIK.IKSolverVR/Arm()

		arm2..ctor()
		this.rightArm = arm2
		RootMotion.FinalIK.IKSolverVR/Leg leg = new RootMotion.FinalIK.IKSolverVR/Leg()

		leg..ctor()
		this.leftLeg = leg
		RootMotion.FinalIK.IKSolverVR/Leg leg2 = new RootMotion.FinalIK.IKSolverVR/Leg()

		leg2..ctor()
		this.rightLeg = leg2
		RootMotion.FinalIK.IKSolverVR/Locomotion locomotion = new RootMotion.FinalIK.IKSolverVR/Locomotion()

		locomotion..ctor()
		this.locomotion = locomotion
		RootMotion.FinalIK.IKSolverVR/Leg[] local23 = new RootMotion.FinalIK.IKSolverVR/Leg[2]
		this.legs = local23
		RootMotion.FinalIK.IKSolverVR/Arm[] local24 = new RootMotion.FinalIK.IKSolverVR/Arm[2]
		this.arms = local24

		base..ctor()
		return


