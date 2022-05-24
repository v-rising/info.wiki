Type: Locomotion


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	UnityEngine.Vector3 get_centerOfMass()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	System.Void set_centerOfMass(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<centerOfMass>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	System.Void Initiate(UnityEngine.Vector3[] positions, UnityEngine.Quaternion[] rotations, System.Boolean hasToes)
		this.leftFootIndex = Footstep
		System.Int64 local4 = 2
		this.rightFootIndex = Footstep
		RootMotion.FinalIK.IKSolverVR/Footstep[] local5 = new RootMotion.FinalIK.IKSolverVR/Footstep[2]
		System.Int32 length = rotations.Length
		UnityEngine.Quaternion local7 = rotations[0]
		System.Int32 leftFootIndex = this.leftFootIndex
		RootMotion.FinalIK.IKSolverVR/Footstep local9 = local5[positions]
		local5 += local5
		RootMotion.FinalIK.IKSolverVR/Footstep local12 = local5[rotations]

		UnityEngine.Vector3 left = UnityEngine.Vector3.left
		RootMotion.FinalIK.IKSolverVR/Footstep footstep = new RootMotion.FinalIK.IKSolverVR/Footstep()
		footstep.stepSpeed = 3

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		footstep.rotation = constant12

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		footstep.stepToRootRot = constant13

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		footstep.stepFromRot = constant14

		UnityEngine.Quaternion identity4 = UnityEngine.Quaternion.identity
		footstep.stepToRot = constant15

		UnityEngine.Quaternion identity5 = UnityEngine.Quaternion.identity
		footstep.footRelativeToRoot = constant16

		footstep..ctor()
		footstep.characterSpaceOffset.z = identity5
		footstep.position.z = local9
		footstep.rotation = local12
		footstep.stepFrom.z = local9
		footstep.stepTo.z = local9
		footstep.stepFromRot = local12
		footstep.<stepProgress>k__BackingField = 1
		footstep.stepToRot = local12
		footstep.stepToRootRot = local7

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		footstep.footRelativeToRoot = constant18

		if (quaternion2 != 0)
		    local5[0] = footstep
		    System.Int32 length2 = rotations.Length
		    System.Int32 rightFootIndex = this.rightFootIndex
		    UnityEngine.Quaternion local34 = rotations[0]
		    quaternion2 += quaternion2

		    UnityEngine.Vector3 right = UnityEngine.Vector3.right
		    RootMotion.FinalIK.IKSolverVR/Footstep footstep2 = new RootMotion.FinalIK.IKSolverVR/Footstep()
		    footstep2.stepSpeed = 3

		    UnityEngine.Quaternion identity6 = UnityEngine.Quaternion.identity
		    footstep2.rotation = constant26

		    UnityEngine.Quaternion identity7 = UnityEngine.Quaternion.identity
		    footstep2.stepToRootRot = constant27

		    UnityEngine.Quaternion identity8 = UnityEngine.Quaternion.identity
		    footstep2.stepFromRot = constant28

		    UnityEngine.Quaternion identity9 = UnityEngine.Quaternion.identity
		    footstep2.stepToRot = constant29

		    UnityEngine.Quaternion identity10 = UnityEngine.Quaternion.identity
		    footstep2.footRelativeToRoot = constant30

		    footstep2..ctor()
		    footstep2.characterSpaceOffset.z = identity10
		    footstep2.position.z = footstep
		    footstep2.rotation = local12
		    footstep2.stepFrom.z = footstep
		    footstep2.stepTo.z = footstep
		    footstep2.stepFromRot = local12
		    footstep2.<stepProgress>k__BackingField = 1
		    footstep2.stepToRot = local12
		    footstep2.stepToRootRot = local34

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		    footstep2.footRelativeToRoot = constant32

		    if (quaternion4 == 0)
                goto INSN_1839F5641
            endif
		    local5[1] = footstep2
		    this.footsteps = local5
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	System.Void Reset(UnityEngine.Vector3[] positions, UnityEngine.Quaternion[] rotations)
		System.Int32 length = positions.Length
		UnityEngine.Vector3 local4 = positions[8]
		UnityEngine.Vector3 local5 = positions[2]

		System.Single single = UnityEngine.Mathf.Clamp01(0.25) //(Single value)
		System.Single single2 = this.offset.z
		UnityEngine.Quaternion local9 = rotations[0]

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.z
		this.lastComPosition.z = local4

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps = this.footsteps
		System.Single single4 = zero.z
		this.comVelocity.z = single4
		System.Int32 length2 = rotations.Length
		RootMotion.FinalIK.IKSolverVR/Footstep local18 = footsteps[0]
		System.Int32 leftFootIndex = this.leftFootIndex
		leftFootIndex += 2
		leftFootIndex += leftFootIndex
		UnityEngine.Quaternion local20 = rotations[0]
		local18.position.z = leftFootIndex
		local18.stepFrom.z = leftFootIndex
		local18.stepTo.z = leftFootIndex
		local18.rotation = 
		local18.<stepProgress>k__BackingField = 1
		local18.stepFromRot = 
		local18.stepToRot = 
		local18.stepToRootRot = local20
		RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps2 = this.footsteps
		System.Int32 length3 = rotations.Length
		RootMotion.FinalIK.IKSolverVR/Footstep local23 = footsteps2[1]
		System.Int32 rightFootIndex = this.rightFootIndex
		leftFootIndex = rightFootIndex
		leftFootIndex += 2
		leftFootIndex += leftFootIndex
		UnityEngine.Quaternion local25 = rotations[0]
		local23.position.z = leftFootIndex
		local23.stepFrom.z = leftFootIndex
		local23.stepTo.z = leftFootIndex
		local23.rotation = 
		local23.<stepProgress>k__BackingField = 1
		local23.stepFromRot = 
		local23.stepToRot = 
		local23.stepToRootRot = local25
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	System.Void AddDeltaRotation(UnityEngine.Quaternion delta, UnityEngine.Vector3 pivot)
		System.Single single = pivot.z
		System.Single single2 = this.lastComPosition.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.z
		System.Single single4 = pivot.z
		RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps = this.footsteps
		this.lastComPosition.z = single3
		ulong local10 = 0
		System.Int32 length = footsteps.Length

		if (local10 < length)
		    RootMotion.FinalIK.IKSolverVR/Footstep footstep = footsteps[local10]
		    UnityEngine.Quaternion rotation = footstep.rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		    footstep.rotation = constant12
		    UnityEngine.Quaternion stepFromRot = footstep.stepFromRot

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		    footstep.stepFromRot = constant16
		    UnityEngine.Quaternion stepToRot = footstep.stepToRot

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		    footstep.stepToRot = constant20
		    UnityEngine.Quaternion stepToRootRot = footstep.stepToRootRot

		    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single5 = pivot.z
		    System.Single single6 = footstep.position.z
		    footstep.stepToRootRot = constant21

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single7 = pivot.z
		    footstep.position.z = single7

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single8 = pivot.z
		    footstep.stepFrom.z = single8

		    UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single9 = pivot.z
		    local10 += 1
		    footstep.stepTo.z = single9
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	System.Void AddDeltaPosition(UnityEngine.Vector3 delta)
		System.Single single = this.lastComPosition.z
		RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps = this.footsteps
		ulong local6 = 0
		this.lastComPosition.z = single
		System.Int32 length = footsteps.Length

		if (local6 < length)
		    RootMotion.FinalIK.IKSolverVR/Footstep footstep = footsteps[local6]
		    System.Single single2 = footstep.position.z
		    footstep.position.z = single2
		    System.Single single3 = footstep.stepFrom.z
		    footstep.stepFrom.z = single3
		    System.Single single4 = footstep.stepTo.z
		    local6 += 1
		    footstep.stepTo.z = single4
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	System.Void Solve(RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone, RootMotion.FinalIK.IKSolverVR/Spine spine, RootMotion.FinalIK.IKSolverVR/Leg leftLeg, RootMotion.FinalIK.IKSolverVR/Leg rightLeg, RootMotion.FinalIK.IKSolverVR/Arm leftArm, RootMotion.FinalIK.IKSolverVR/Arm rightArm, System.Int32 supportLegIndex, UnityEngine.Vector3& leftFootPosition, UnityEngine.Vector3& rightFootPosition, UnityEngine.Quaternion& leftFootRotation, UnityEngine.Quaternion& rightFootRotation, System.Single& leftFootOffset, System.Single& rightFootOffset, System.Single& leftHeelOffset, System.Single& rightHeelOffset)
		ulong local17 = 0

		if (local17 < this.weight)

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    System.Single single = up.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single2 = vector3.z

		    RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis = spine.pelvis
		    System.Single single3 = pelvis.solverPosition.z

		    RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis2 = spine.pelvis
		    System.Single single4 = leftLeg.<thighRelativeToPelvis>k__BackingField.z

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single5 = vector32.z

		    RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis3 = spine.pelvis
		    System.Single single6 = pelvis3.solverPosition.z

		    RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis4 = spine.pelvis
		    System.Single single7 = leftLeg.<thighRelativeToPelvis>k__BackingField.z

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single8 = vector33.z
		    RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps = this.footsteps
		    RootMotion.FinalIK.IKSolverVR/Footstep local46 = footsteps[0]
		    System.Single footDistance = this.footDistance

		    UnityEngine.Vector3 left = UnityEngine.Vector3.left
		    single6 = footDistance
		    System.Single single9 = left.z
		      = footDistance * .
		    local46.characterSpaceOffset.z = footDistance
		    RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps2 = this.footsteps
		    RootMotion.FinalIK.IKSolverVR/Footstep local52 = footsteps2[1]
		    System.Single footDistance2 = this.footDistance

		    UnityEngine.Vector3 right = UnityEngine.Vector3.right
		    single6 = footDistance2
		    footDistance = footDistance2
		    System.Single single10 = right.z
		      = footDistance2 * .
		    ulong local57 = 0
		    local52.characterSpaceOffset.z = footDistance2
		    System.Single single11 = spine.faceDirection.z

		    UnityEngine.Vector3 vector34 = RootMotion.V3Tools.ExtractVertical()
		    footDistance = footDistance2
		    System.Single single12 = vector34.z
		    single11 = footDistance2

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    if (local52 != 0)

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis()

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		    endif
            

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single13 = zero.z
		    this.<centerOfMass>k__BackingField.z = single13
		    System.Single single14 = zero.z

		    RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis5 = spine.pelvis
		    System.Single single15 = pelvis5.solverPosition.z
		    footDistance2 = single11
		    this.<centerOfMass>k__BackingField.z = single15

		    RootMotion.FinalIK.IKSolverVR/VirtualBone head = spine.head
		    System.Single single16 = head.solverPosition.z
		    footDistance2 = single11
		    footDistance = single11
		    single11 = footDistance
		    this.<centerOfMass>k__BackingField.z = single16
		      = single16.
		    footDistance = single11
		    this.<centerOfMass>k__BackingField.z = single16
		      = single16.
		    single15 = single11
		    single11 = single15
		    this.<centerOfMass>k__BackingField.z = single16
		    System.Single single17 = this.offset.z

		    UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single18 = vector35.z
		    ulong local83 = 0
		    this.<centerOfMass>k__BackingField.z = single18

		    System.Single deltaTime = UnityEngine.Time.deltaTime

		    if (deltaTime <= local17)
                goto INSN_1839F61CB
            endif
		    System.Single single19 = this.lastComPosition.z
		    System.Single single20 = this.<centerOfMass>k__BackingField.z
		    ulong local87 = 0

		    System.Single deltaTime2 = UnityEngine.Time.deltaTime
		    single16 = deltaTime2
		    single11 = single16
		    single20 = single11
		    single16 = single20

		    INSN_1839F61CB:

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    System.Single single21 = zero2.z
		    this.comVelocity.z = single21
		    System.Single single22 = this.<centerOfMass>k__BackingField.z
		    this.lastComPosition.z = single22
		    System.Single single23 = this.comVelocity.z

		    UnityEngine.Vector3 vector36 = UnityEngine.Vector3.ClampMagnitude(local87, single11) //(Vector3 vector, Single maxLength)
		    System.Single velocityFactor = this.velocityFactor
		    System.Single single24 = vector36.z
		    single20 = single11
		    ulong local99 = 0
		      = velocityFactor * .
		    single20 = velocityFactor
		    single20 = single11
		    this.comVelocity.z = velocityFactor
		    System.Single single25 = this.<centerOfMass>k__BackingField.z

		    RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis6 = spine.pelvis
		    System.Single single26 = rootBone.solverPosition.z

		    UnityEngine.Vector3 vector37 = RootMotion.V3Tools.PointToPlane()
		    System.Single single27 = vector37.z
		    System.Single single28 = rootBone.solverPosition.z

		    UnityEngine.Vector3 vector38 = RootMotion.V3Tools.PointToPlane()
		    System.Single single29 = vector38.z
		    RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps3 = this.footsteps
		    System.Int32 length = footsteps3.Length
		    RootMotion.FinalIK.IKSolverVR/Footstep local112 = footsteps3[0]
		    RootMotion.FinalIK.IKSolverVR/Footstep local113 = footsteps3[1]
		    System.Single single30 = local112.position.z

		    System.Single single31 = UnityEngine.Mathf.Clamp01(0.5) //(Single value)
		    local94 = single11
		    UnityEngine.Quaternion solverRotation = rootBone.solverRotation

		    UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		    ulong local121 = 0

		    UnityEngine.Vector3 vector39 = UnityEngine.Quaternion.op_Multiply()
		    single31 = velocityFactor

		    System.Single single32 = UnityEngine.Vector3.Angle()
		    System.Single local127 = single32 * this.comAngleMlp
		    RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps4 = this.footsteps

		    while (local57 < footsteps4.Length)
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep = footsteps4[local57]
		        System.Boolean local130 = local121 == local57
		        local57 += 1
		        footstep.isSupportLeg = local130
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps5 = this.footsteps
		    endwhile
            

		    while (local57 < footsteps5.Length)
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep2 = footsteps5[local57]
		        System.Single relaxLegTwistMinAngle = this.relaxLegTwistMinAngle

		        footstep2.UpdateStanding()

		        UnityEngine.Vector3 vector310 = UnityEngine.Quaternion.op_Multiply()
		        relaxLegTwistMinAngle = velocityFactor
		        single11 = local133
		        velocityFactor = single29
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps6 = this.footsteps
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep3 = footsteps6[local57]
		        System.Single single33 = rootBone.solverPosition.z

		        System.Boolean boolean = this.StepBlocked()

		        if (boolean == False)
		            RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps7 = this.footsteps
		            RootMotion.FinalIK.IKSolverVR/Footstep footstep4 = footsteps7[local57]

		            footstep4.UpdateStepping()
		        endif
                
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps8 = this.footsteps
		        local57 += 1

		        if (footsteps8 == 0)
		        endwhile
                
		        goto INSN_1839F674D
                

		        INSN_1839F674D:
		        System.Int32 length2 = footsteps8.Length

		        while (local57 < length2)
		            RootMotion.FinalIK.IKSolverVR/Footstep footstep5 = footsteps8[local57]
		            System.Single stepProgress = footstep5.<stepProgress>k__BackingField
		            local57 += 1
		        endwhile
                
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps9 = this.footsteps

		        if (local57 >= footsteps9.Length)
                    goto INSN_1839F6EE2
                endif
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep6 = footsteps9[local57]

		        UnityEngine.Vector3 vector311 = UnityEngine.Quaternion.op_Multiply()
		        relaxLegTwistMinAngle = velocityFactor
		        local133 = velocityFactor
		        System.Single single34 = vector311.z
		        velocityFactor = local133

		        if (local57 != 0)
                    goto INSN_1839F68D4
                endif

		        INSN_1839F68D4:
		          = single34.
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps10 = this.footsteps
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep7 = footsteps10[local57]

		        System.Single single35 = UnityEngine.Vector3.Distance()
		        System.Single local165 = solverRotation * this.maxLegStretch
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps11 = this.footsteps
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep8 = footsteps11[local57]

		        UnityEngine.Vector3 vector312 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single36 = vector312.z
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps12 = this.footsteps
		        System.Int32 length3 = footsteps12.Length

		        if (local57 >= length3)
                    goto INSN_1839F6C96
                endif

		        if (local57 == null)
                    goto INSN_1839F6C88
                endif

		        if (1 != 0)
                    goto INSN_1839F6C88
                endif
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep9 = footsteps12[local57]
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep10 = footsteps12[local57]

		        System.Single single37 = UnityEngine.Vector3.Distance()
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps13 = this.footsteps
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep11 = footsteps13[local57]

		        System.Single sqrMagnitude = footstep11.sqrMagnitude
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps14 = this.footsteps
		        local165 = sqrMagnitude
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep12 = footsteps14[local57]

		        System.Single sqrMagnitude2 = footstep12.sqrMagnitude

		        if (sqrMagnitude2 > local165)
                    goto INSN_1839F6C83
                endif
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps15 = this.footsteps
		        System.Int32 length4 = footsteps15.Length
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep13 = footsteps15[local57]
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep14 = footsteps15[local57]

		        System.Boolean lineSphereCollision = RootMotion.FinalIK.IKSolverVR/Locomotion.GetLineSphereCollision()

		        INSN_1839F6C83:

		        if (lineSphereCollision != False)
                    goto INSN_1839F6C96
                endif

		        INSN_1839F6C88:
		        local57 += 1

		        INSN_1839F6C96:
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps16 = this.footsteps
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep15 = footsteps16[local57]

		        [instruction error - managed method being called is null]

		        System.Boolean isEqualUsingDot = UnityEngine.Quaternion.IsEqualUsingDot()

		        if (isEqualUsingDot == False)
                    goto INSN_1839F6D02
                endif

		        INSN_1839F6D02:
		        ulong local209 = 0

		        System.Single single38 = UnityEngine.Mathf.Min(local209, 1) //(Single a, Single b)

		        if (lineSphereCollision == False)
                    goto INSN_1839F6D45
                endif

		        if (single38 <= this.angleThreshold)
                    goto INSN_1839F6EBA
                endif

		        INSN_1839F6D45:
		        RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps17 = this.footsteps
		        RootMotion.FinalIK.IKSolverVR/Footstep footstep16 = footsteps17[local57]



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	UnityEngine.Vector3 get_leftFootstepPosition()
		System.Single velocityFactor = this.velocityFactor
		this. = velocityFactor
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	UnityEngine.Vector3 get_rightFootstepPosition()
		System.Single velocityFactor = this.velocityFactor
		this. = velocityFactor
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	UnityEngine.Quaternion get_leftFootstepRotation()
		System.Single maxLegStretch = this.maxLegStretch
		this. = maxLegStretch
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	UnityEngine.Quaternion get_rightFootstepRotation()
		System.Single maxLegStretch = this.maxLegStretch
		this. = maxLegStretch
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	System.Boolean StepBlocked(UnityEngine.Vector3 fromPosition, UnityEngine.Vector3 toPosition, UnityEngine.Vector3 rootPosition)
		ulong local4 = 0
		UnityEngine.LayerMask blockingLayers = this.blockingLayers

		[instruction error - managed method being called is null]

		if (local4 != -1)

		    if (this.blockingEnabled != False)
		        System.Single raycastRadius = this.raycastRadius
		        System.Single single = toPosition.z
		        ulong local11 = 0

		        if (local11 < raycastRadius)

		            System.Single magnitude = blockingLayers.magnitude
		            UnityEngine.LayerMask blockingLayers2 = this.blockingLayers

		            [instruction error - managed method being called is null]

		            System.Boolean boolean = UnityEngine.Physics.SphereCast()
		            return boolean
		        endif
                

		        System.Single magnitude2 = blockingLayers.magnitude
		        UnityEngine.LayerMask blockingLayers3 = this.blockingLayers

		        [instruction error - managed method being called is null]

		        System.Boolean boolean2 = UnityEngine.Physics.Raycast()
		    endif
            



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	System.Boolean CanStep()
		RootMotion.FinalIK.IKSolverVR/Footstep[] footsteps = this.footsteps
		ulong local2 = 0
		System.Int32 length = footsteps.Length

		while (local2 < length)
		    RootMotion.FinalIK.IKSolverVR/Footstep footstep = footsteps[local2]
		    System.Single stepProgress = footstep.<stepProgress>k__BackingField
		    local2 += 1
		endwhile
        
		goto INSN_1839F4F0B
        
		ulong local6 = 0
		return local6

		INSN_1839F4F0B:
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	static System.Boolean GetLineSphereCollision(UnityEngine.Vector3 lineStart, UnityEngine.Vector3 lineEnd, UnityEngine.Vector3 sphereCenter, System.Single sphereRadius)

		System.Single magnitude = lineStart.magnitude
		ulong local10 = 0

		System.Single magnitude2 = lineStart.magnitude

		if (magnitude <= magnitude2)

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation(lineStart, local10) //(Vector3 forward, Vector3 upwards)

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    ulong local18 = 0
		else
		    ulong local20 = 0
		endif
        
		return local20



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Locomotion
	System.Void .ctor()
		this.weight = 1
		this.footDistance = 0.3
		this.stepThreshold = 0.4
		this.angleThreshold = 60
		this.comAngleMlp = 1
		this.maxVelocity = 0.4
		this.velocityFactor = 0.4
		this.maxLegStretch = 1
		this.rootSpeed = 20
		this.stepSpeed = 3
		this.relaxLegTwistMinAngle = 20
		this.relaxLegTwistSpeed = 400
		this.stepInterpolation = 3
		this.raycastRadius = 0.2
		this.raycastHeight = 0.2
		UnityEngine.Events.UnityEvent unityEvent = new UnityEngine.Events.UnityEvent()

		unityEvent..ctor()
		this.onLeftFootstep = unityEvent
		UnityEngine.Events.UnityEvent unityEvent2 = new UnityEngine.Events.UnityEvent()

		unityEvent2..ctor()
		this.onRightFootstep = unityEvent2
		ulong local5 = 0
		RootMotion.FinalIK.IKSolverVR/Footstep[] local6 = new RootMotion.FinalIK.IKSolverVR/Footstep[local5]
		this.footsteps = local6

		base..ctor()
		return


