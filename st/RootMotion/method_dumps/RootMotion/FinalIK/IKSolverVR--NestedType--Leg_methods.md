Type: Leg


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	UnityEngine.Vector3 get_position()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void set_position(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<position>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	UnityEngine.Quaternion get_rotation()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void set_rotation(UnityEngine.Quaternion value)
		this.<rotation>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Boolean get_hasToes()
		System.Boolean hasToes = this.<hasToes>k__BackingField
		return hasToes



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void set_hasToes(System.Boolean value)
		this.<hasToes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_thigh()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local2 = bones[0]
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_calf()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local2 = bones[1]
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_foot()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local2 = bones[2]
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_toes()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local2 = bones[3]
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_lastBone()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 length = bones.Length
		System.Int32 local3 = length - 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local3]
		return virtualBone
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	UnityEngine.Vector3 get_thighRelativeToPelvis()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void set_thighRelativeToPelvis(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<thighRelativeToPelvis>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void OnRead(UnityEngine.Vector3[] positions, UnityEngine.Quaternion[] rotations, System.Boolean hasChest, System.Boolean hasNeck, System.Boolean hasShoulders, System.Boolean hasToes, System.Boolean hasLegs, System.Int32 rootIndex, System.Int32 index)
		System.Int32 length = positions.Length
		System.Int32 length2 = rotations.Length
		 += 2
		 += VirtualBone
		 += VirtualBone
		 += 3
		 += VirtualBone
		 += VirtualBone

		if ( == 0)
		    this.<hasToes>k__BackingField = 
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] local12 = new RootMotion.FinalIK.IKSolverVR/VirtualBone[0]
		    this.bones = local12
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		    if ( == 0)

		        virtualBone..ctor()

		        if (virtualBone != 0)

		            if (virtualBone == 0)
                        goto INSN_1839F1659
                    endif
		        endif
                
		        bones[0] = virtualBone
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone2..ctor()

		        if (virtualBone2 == 0)
                    goto INSN_1839F0F5A
                endif

		        if (virtualBone2 == 0)
                    goto INSN_1839F1679
                endif

		        INSN_1839F0F5A:
		        bones2[1] = virtualBone2
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone3..ctor()

		        if (virtualBone3 == 0)
                    goto INSN_1839F0FD4
                endif

		        if (virtualBone3 == 0)
                    goto INSN_1839F1699
                endif

		        INSN_1839F0FD4:
		        bones3[2] = virtualBone3
		        this.IKPosition.z = 
		        this.IKRotation = 
		    else

		        virtualBone..ctor()

		        if (virtualBone != 0)

		            if (virtualBone == 0)
                        goto INSN_1839F16B9
                    endif
		        endif
                
		        bones[0] = virtualBone
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone4 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone4..ctor()

		        if (virtualBone4 == 0)
                    goto INSN_1839F10AF
                endif

		        if (virtualBone4 == 0)
                    goto INSN_1839F16D9
                endif

		        INSN_1839F10AF:
		        bones4[1] = virtualBone4
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone5 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone5..ctor()

		        if (virtualBone5 == 0)
                    goto INSN_1839F1129
                endif

		        if (virtualBone5 == 0)
                    goto INSN_1839F16F9
                endif

		        INSN_1839F1129:
		        bones5[2] = virtualBone5
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone6 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		        virtualBone6..ctor()

		        if (virtualBone6 == 0)
                    goto INSN_1839F11A8
                endif

		        if (virtualBone6 == 0)
                    goto INSN_1839F1719
                endif

		        INSN_1839F11A8:
		        bones6[3] = virtualBone6
		        this.IKPosition.z = bones5
		        this.IKRotation = 
		    endif
            

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		    UnityEngine.Quaternion rootRotation = this.rootRotation
		    System.Single single = vector3.z
		    this.bendNormal.z = single

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		    System.Single single2 = this.bendNormal.z

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Quaternion iKRotation = this.IKRotation
		    System.Single single3 = vector32.z
		    this.bendNormalRelToPelvis.z = single3

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()
		    System.Single single4 = this.bendNormal.z

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single5 = vector33.z
		    UnityEngine.Quaternion iKRotation2 = this.IKRotation
		    this.bendNormalRelToTarget.z = single5
		    this.<rotation>k__BackingField = iKRotation2
		endif
        
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones7 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local54 = bones7[0]

		local54.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones8 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local57 = bones8[1]

		local57.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones9 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local60 = bones9[2]
		RootMotion.FinalIK.IKSolverVR/VirtualBone local61 = bones9[0]

		local61.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones10 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local64 = bones10[1]

		local64.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones11 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local67 = bones11[2]

		local67.Read()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones12 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local70 = bones12[3]

		local70.Read()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void PreSolve()
		UnityEngine.Transform target = this.target
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(target, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform target2 = this.target

		    UnityEngine.Vector3 position = target.position
		    UnityEngine.Transform target3 = this.target
		    System.Single single = position.z
		    this.IKPosition.z = single

		    UnityEngine.Quaternion rotation = target.rotation
		    this.IKRotation = constant12
		endif
        
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local13 = bones[2]
		System.Single single2 = local13.solverPosition.z
		this.footPosition.z = single2
		RootMotion.FinalIK.IKSolverVR/VirtualBone local15 = bones[2]
		UnityEngine.Quaternion solverRotation = local15.solverRotation
		this.footRotation = solverRotation
		System.Int32 length = bones.Length
		System.Int32 local18 = length - 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local18]
		System.Single single3 = virtualBone.solverPosition.z
		this.<position>k__BackingField.z = single3
		System.Int32 length2 = bones.Length
		System.Int32 local22 = length2 - 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[local22]
		UnityEngine.Quaternion solverRotation2 = virtualBone2.solverRotation
		System.Single rotationWeight = this.rotationWeight
		ulong local26 = 0
		this.<rotation>k__BackingField = solverRotation2

		if (rotationWeight <= local26)
            goto INSN_1839F198D
        endif

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()

		this.ApplyRotationOffset()

		INSN_1839F198D:
		System.Single positionWeight = this.positionWeight

		if (positionWeight <= local26)
            goto INSN_1839F1A08
        endif

		this.ApplyPositionOffset()

		INSN_1839F1A08:

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local41 = bones2[0]

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single4 = vector3.z
		this.<thighRelativeToPelvis>k__BackingField.z = single4
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local48 = bones3[0]

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local53 = bones4[1]

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		this.calfRelToThigh = constant35
		System.Int32 length3 = bones5.Length
		System.Int32 local59 = length3 - 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones5[local59]

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Inverse()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local65 = bones6[0]

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.op_Multiply()
		this.thighRelToFoot = constant43

		if (this.useAnimatedBendNormal != False)
            goto INSN_1839F1D1C
        endif
		System.Single bendToTargetWeight = this.bendToTargetWeight

		if (local26 >= bendToTargetWeight)
            goto INSN_1839F1CF4
        endif

		if (bendToTargetWeight >= 1)
            goto INSN_1839F1CC9
        endif

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Slerp()

		INSN_1839F1CC9:

		UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()

		INSN_1839F1CF4:

		UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()

		INSN_1839F1D1C:
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones7 = this.bones
		System.Int32 length4 = bones7.Length
		RootMotion.FinalIK.IKSolverVR/VirtualBone local91 = bones7[1]
		RootMotion.FinalIK.IKSolverVR/VirtualBone local92 = bones7[0]
		RootMotion.FinalIK.IKSolverVR/VirtualBone local95 = bones7[2]

		UnityEngine.Vector3 vector37 = UnityEngine.Vector3.Cross()
		System.Single single5 = vector37.z
		this.bendNormal.z = single5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void ApplyOffsets()

		this.ApplyPositionOffset()
		UnityEngine.Quaternion footRotationOffset = this.footRotationOffset

		this.ApplyRotationOffset()

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		System.Single single = this.footPosition.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		this.footPosition.z = single2

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		UnityEngine.Transform bendGoal = this.bendGoal
		ulong local21 = 0
		this.footRotation = constant6
		ulong local24 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(bendGoal, local24) //(Object x, Object y)

		if (boolean != False)
		    System.Single bendGoalWeight = this.bendGoalWeight

		    if (bendGoalWeight > local21)
		        UnityEngine.Transform bendGoal2 = this.bendGoal

		        UnityEngine.Vector3 position = bendGoal.position
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone local31 = bones[0]

		        UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		        System.Int32 length = bones2.Length
		        RootMotion.FinalIK.IKSolverVR/VirtualBone local41 = bones2[0]
		        RootMotion.FinalIK.IKSolverVR/VirtualBone local42 = bones2[2]

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.LookRotation()

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse()

		        UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		        System.Single local53 = footRotationOffset * 57.29578
		        System.Single local54 = local53 * this.bendGoalWeight
		    endif
            

		    if (local42 == 0)
                goto INSN_1839EF546
            endif
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		    System.Int32 length2 = bones3.Length
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local57 = bones3[0]
		    System.Int32 local58 = length2 - 1
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones3[local58]

		    UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.AngleAxis()
		    System.Single single3 = this.bendNormal.z

		    UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single4 = vector34.z
		    this.bendNormal.z = single4
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local69 = bones4[0]

		    UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()

		    UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.AngleAxis()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local78 = bones5[0]

		    UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()
		    local69.solverRotation = constant42

		    INSN_1839EF546:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void ApplyPositionOffset(UnityEngine.Vector3 offset, System.Single weight)
		ulong local3 = 0

		if (local3 < weight)
		    System.Single single = offset.z
		    System.Single single2 = this.footPosition.z
		    this.footPosition.z = single2
		    System.Single single3 = this.<position>k__BackingField.z
		    this.<position>k__BackingField.z = single3
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void ApplyRotationOffset(UnityEngine.Quaternion offset, System.Single weight)
		ulong local3 = 0

		if (local3 < weight)

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()
		    offset.x = constant4

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		    this.footRotation = constant7

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		    this.<rotation>k__BackingField = constant8

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single = vector3.z
		    this.bendNormal.z = single

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single2 = vector32.z
		    this.footPosition.z = single2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void Solve(System.Boolean stretch)

		if (stretch != False)

		    if ( < 1)

		        this.Stretching()
		    endif
            
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		    System.Int32 2 = 2
		    System.Single single = this.footPosition.z
		    System.Int32 1 = 1

		    RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveTrigonometric()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local11 = bones2[2]

		    base.RotateTo()

		    if (this.<hasToes>k__BackingField == False)
                goto INSN_1839F37A4
            endif
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		    System.Int32 length = bones3.Length
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local15 = bones3[2]
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local16 = bones3[0]
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local19 = bones3[3]

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		    System.Int32 3 = 3
		    System.Int32 2 = 2
		    System.Single single2 = this.<position>k__BackingField.z

		    RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveTrigonometric()

		    this.FixTwistRotations()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local31 = bones5[3]
		    UnityEngine.Quaternion rotation = this.<rotation>k__BackingField
		    local31.solverRotation = rotation
		    return

		    INSN_1839F37A4:

		    .FixTwistRotations()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void FixTwistRotations()

		if ( < 1)
		    System.Single bendToTargetWeight = this.bendToTargetWeight
		    ulong local2 = 0

		    if (bendToTargetWeight > local2)

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone local8 = bones[0]

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone local13 = bones2[1]
		        RootMotion.FinalIK.IKSolverVR/VirtualBone local14 = bones2[0]

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.FromToRotation()
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone local21 = bones3[0]

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		        RootMotion.FinalIK.IKSolverVR/VirtualBone local24 = bones3[0]

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Slerp()
		        local24.solverRotation = constant22
		    endif
            
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local32 = bones4[0]

		    UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local38 = bones5[1]

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local43 = bones6[2]
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local44 = bones6[1]

		    UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.FromToRotation()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones7 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local51 = bones7[1]

		    UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.op_Multiply()
		    local51.solverRotation = constant39
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void Stretching()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 length = bones.Length
		RootMotion.FinalIK.IKSolverVR/VirtualBone local3 = bones[0]
		RootMotion.FinalIK.IKSolverVR/VirtualBone local5 = bones[1]

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single legLengthMlp = this.legLengthMlp

		if (local5 != 0)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		    System.Int32 length2 = bones2.Length
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local13 = bones2[1]
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local14 = bones2[0]
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local18 = bones2[2]
		    System.Single single = local13.solverPosition.z
		    local13.solverPosition.z = single
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local22 = bones3[2]
		    System.Single single2 = local22.solverPosition.z
		    local22.solverPosition.z = single2

		    if (this.<hasToes>k__BackingField != False)
		        RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		        RootMotion.FinalIK.IKSolverVR/VirtualBone local25 = bones4[3]
		        System.Single single3 = local25.solverPosition.z
		        local25.solverPosition.z = single3
		    endif
            
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local28 = bones5[0]

		    System.Single single4 = UnityEngine.Vector3.Distance()
		    UnityEngine.AnimationCurve stretchCurve = this.stretchCurve

		    System.Single single5 = stretchCurve.Evaluate(single4) //(Single time)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		    legLengthMlp = single5
		    System.Single local37 = legLengthMlp * this.positionWeight
		    System.Int32 length3 = bones6.Length
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local39 = bones6[1]
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local40 = bones6[0]
		    single5 = single4
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local43 = bones6[2]
		    single5 = single4
		    System.Single single6 = local39.solverPosition.z
		    single5 = single4
		    single5 = local4
		    local39.solverPosition.z = single6
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones7 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local47 = bones7[2]
		    System.Single single7 = local47.solverPosition.z
		    single4 = single5
		    single5 = local37
		    local47.solverPosition.z = single7

		    if (this.<hasToes>k__BackingField == False)
                goto INSN_1839F3D88
            endif
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones8 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local50 = bones8[3]
		    System.Single single8 = local50.solverPosition.z
		    single4 = single5
		    local50.solverPosition.z = single8

		    INSN_1839F3D88:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void Write(UnityEngine.Vector3[]& solvedPositions, UnityEngine.Quaternion[]& solvedRotations)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 index = this.index
		RootMotion.FinalIK.IKSolverVR/VirtualBone local5 = bones[0]
		bones += bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local8 = bones2[1]
		System.Int32 index2 = this.index
		index2 += 1
		index2 += 2
		index2 += index2
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local12 = bones3[2]
		System.Int32 index3 = this.index
		index3 += 2
		index3 += 2
		index3 += index3
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		System.Int32 index4 = this.index
		RootMotion.FinalIK.IKSolverVR/VirtualBone local17 = bones4[0]
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local20 = bones5[1]
		System.Int32 index5 = this.index
		index5 += 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local24 = bones6[2]
		System.Int32 index6 = this.index
		index6 += 2
		System.Single single = local24.solverPosition.z

		if (this.<hasToes>k__BackingField != False)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones7 = this.bones
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local28 = bones7[3]
		    System.Int32 index7 = this.index
		    index7 += 3
		    index7 += 2
		    index7 += index7
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones8 = this.bones
		    System.Int32 index8 = this.index
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local33 = bones8[3]
		    index8 += 3
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void ResetOffsets()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.footPositionOffset.z = single

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.footRotationOffset = constant4

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single2 = zero2.z
		this.heelPositionOffset.z = single2
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Leg
	System.Void .ctor()

		if (constant1 == 0)
		endif
        
		this.bendToTargetWeight = 0.5
		this.legLengthMlp = 1
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor()
		this.stretchCurve = animationCurve

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.IKRotation = constant8

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		this.footRotationOffset = constant10

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		this.footRotation = constant12

		UnityEngine.Quaternion identity4 = UnityEngine.Quaternion.identity
		this.calfRelToThigh = constant14

		UnityEngine.Quaternion identity5 = UnityEngine.Quaternion.identity
		this.thighRelToFoot = constant17
		ulong local13 = 0
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] local14 = new RootMotion.FinalIK.IKSolverVR/VirtualBone[local13]
		this.bones = local14

		UnityEngine.Quaternion identity6 = UnityEngine.Quaternion.identity
		this.index = 4294967295
		this.rootRotation = constant22

		base..ctor()
		return


