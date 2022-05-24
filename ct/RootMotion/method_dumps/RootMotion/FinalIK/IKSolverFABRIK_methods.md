Type: IKSolverFABRIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void SolveForward(UnityEngine.Vector3 position)

		if ( != 0)

		    this.OnPreSolve()
		    System.Single single = position.z

		    this.ForwardReach()
		    return
		endif
        

		base.LogWarning("Trying to solve uninitiated FABRIK chain.") //(String message)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void SolveBackward(UnityEngine.Vector3 position)

		if ( != 0)
		    System.Single single = position.z
		    ulong local3 = 0

		    if ( == local3)

		        this.BackwardReachUnlimited()

		        this.OnPostSolve()
		        return
		    endif
            

		    this.BackwardReachLimited()

		    this.OnPostSolve()
		    return
		endif
        

		base.LogWarning("Trying to solve uninitiated FABRIK chain.") //(String message)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	UnityEngine.Vector3 GetIKPosition()
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)
		    this. = constant10
		    return this
		endif
        

		UnityEngine.Vector3 position = .position
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void OnInitiate()

		if ( == 0)
		    ulong local1 = 0

		    System.Boolean isPlaying = UnityEngine.Application.isPlaying

		    if (isPlaying != False)
                goto INSN_184F60D19
            endif
		endif
        
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		System.Int32 length = bones.Length
		System.Int32 local5 = length - 1
		RootMotion.FinalIK.IKSolver/Bone bone = bones[local5]
		UnityEngine.Transform transform = bone.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		this.IKPosition.z = single

		INSN_184F60D19:
		RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		ulong local12 = 0

		while (local12 < bones2.Length)
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[local12]
		    UnityEngine.Transform transform2 = bone2.transform

		    UnityEngine.Vector3 position2 = .position
		    System.Single single2 = position2.z
		    bone2.solverPosition.z = single2
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone3 = bones3[local12]
		    UnityEngine.Transform transform3 = bone3.transform

		    UnityEngine.Quaternion rotation = .rotation
		    local12 += 1
		    bone3.solverRotation = constant23
		    RootMotion.FinalIK.IKSolver/Bone[] bones4 = this.bones
		endwhile
        
		System.Int32 length2 = bones4.Length
		System.Boolean[] local25 = new System.Boolean[length2]
		this.limitedBones = local25
		RootMotion.FinalIK.IKSolver/Bone[] bones5 = this.bones
		System.Int32 length3 = bones5.Length
		UnityEngine.Vector3[] local28 = new UnityEngine.Vector3[length3]
		this.solverLocalPositions = local28

		base.InitiateBones()
		RootMotion.FinalIK.IKSolver/Bone[] bones6 = this.bones

		while (local12 < bones6.Length)
		    UnityEngine.Vector3[] solverLocalPositions = this.solverLocalPositions

		    UnityEngine.Quaternion parentSolverRotation = .GetParentSolverRotation()

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		    RootMotion.FinalIK.IKSolver/Bone[] bones7 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone4 = bones7[local12]
		    UnityEngine.Transform transform4 = bone4.transform

		    UnityEngine.Vector3 position3 = .position
		    System.Single single3 = position3.z

		    UnityEngine.Vector3 parentSolverPosition = .GetParentSolverPosition()
		    System.Single single4 = parentSolverPosition.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Int32 0 = 0
		    local12 += 1
		    System.Single single5 = vector3.z
		    solverLocalPositions[1] = single5
		    RootMotion.FinalIK.IKSolver/Bone[] bones8 = this.bones

		    if (bones8 == 0)
		    endwhile
            
		    goto INSN_184F60FBB
            

		    INSN_184F60FBB:
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void OnUpdate()
		System.Single iKPositionWeight = this.IKPositionWeight
		ulong local2 = 0

		if (local2 < iKPositionWeight)
		    ulong local4 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(iKPositionWeight, local4, 1) //(Single value, Single min, Single max)
		    this.IKPositionWeight = single

		    this.OnPreSolve()
		    UnityEngine.Transform target = this.target
		    ulong local9 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(target, local9) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Transform target2 = this.target

		        UnityEngine.Vector3 position = target.position
		        System.Single single2 = position.z
		        this.IKPosition.z = single2
		    endif
            

		    if ( == 0)
                goto INSN_184F618AE
            endif
		    RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		    RootMotion.FinalIK.IKSolver/Bone local16 = bones[0]
		    UnityEngine.Transform transform = local16.transform

		    UnityEngine.Vector3 position2 = local16.position
		    this.IKPosition.z = single

		    INSN_184F618AE:

		    if ( <= 1)
                goto INSN_184F618D5
            endif

		    UnityEngine.Vector3 singularityOffset = local16.GetSingularityOffset()

		    INSN_184F618D5:

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    ulong local26 = 0

		    if ( <= local26)
                goto INSN_184F61A36
            endif

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		    System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		    if (boolean2 == False)
                goto INSN_184F61963
            endif
		    System.Single tolerance = this.tolerance

		    if (tolerance <= local2)
                goto INSN_184F61963
            endif

		    System.Single positionOffset = base.positionOffset
		    System.Single tolerance2 = this.tolerance

		    if (tolerance2 > positionOffset)
                goto INSN_184F61A26
            endif

		    INSN_184F61963:

		    UnityEngine.Vector3 localDirection = this.localDirection
		    RootMotion.FinalIK.IKSolver/IterationDelegate onPreIteration = this.OnPreIteration
		    System.Single single3 = localDirection.z
		    this.lastLocalDirection.z = single3

		    if (onPreIteration == 0)
                goto INSN_184F619A2
            endif

		    onPreIteration.Invoke(local26) //(Int32 i)

		    INSN_184F619A2:

		    if (local26 != 0)
                goto INSN_184F619B9
            endif

		    INSN_184F619B9:
		    ulong local41 = 0

		    UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero

		    this.Solve(local41) //(Vector3 targetPosition)
		    local26 += 1

		    INSN_184F61A26:

		    INSN_184F61A36:

		    this.OnPostSolve()
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Boolean get_boneLengthCanBeZero()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	UnityEngine.Vector3 SolveJoint(UnityEngine.Vector3 pos1, UnityEngine.Vector3 pos2, System.Single length)

		if ( != 0)
		    pos2.z = 0
		endif
        
		System.Single single = pos2.z

		UnityEngine.Vector3 normalized = .normalized
		System.Single single2 = normalized.z
		length = single
		single = length
		this. = single2
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void OnPreSolve()
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		ulong local2 = 0
		ulong local3 = 0
		this.chainLength = local2

		while (local3 < bones.Length)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local2]
		    UnityEngine.Transform transform = bone.transform

		    UnityEngine.Vector3 position = this.position
		    System.Single single = position.z
		    bone.solverPosition.z = single
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[local2]
		    UnityEngine.Transform transform2 = bone2.transform

		    UnityEngine.Quaternion rotation = this.rotation
		    bone2.solverRotation = constant11
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		    System.Int32 length = bones3.Length
		    System.Int32 local16 = length - 1

		    if (local2 < local16)
		        RootMotion.FinalIK.IKSolver/Bone bone3 = bones3[local2]
		        UnityEngine.Transform transform3 = bone3.transform

		        UnityEngine.Vector3 position2 = length.position
		        System.Single single2 = position2.z
		        RootMotion.FinalIK.IKSolver/Bone[] bones4 = this.bones
		        System.Int32 1 = 1
		        RootMotion.FinalIK.IKSolver/Bone bone4 = bones4[]
		        UnityEngine.Transform transform4 = bone4.transform

		        UnityEngine.Vector3 position3 = bone4.position
		        System.Single single3 = position3.z

		        System.Single magnitude = .magnitude
		        bone3.length = magnitude
		        RootMotion.FinalIK.IKSolver/Bone[] bones5 = this.bones
		        RootMotion.FinalIK.IKSolver/Bone bone5 = bones5[local2]
		        UnityEngine.Transform transform5 = bone5.transform

		        UnityEngine.Quaternion rotation2 = .rotation

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse(local3) //(Quaternion rotation)
		        RootMotion.FinalIK.IKSolver/Bone[] bones6 = this.bones
		        RootMotion.FinalIK.IKSolver/Bone bone6 = bones6[]
		        UnityEngine.Transform transform6 = bone6.transform

		        UnityEngine.Vector3 position4 = bone6.position
		        System.Single single4 = position4.z
		        RootMotion.FinalIK.IKSolver/Bone[] bones7 = this.bones
		        RootMotion.FinalIK.IKSolver/Bone bone7 = bones7[local2]
		        UnityEngine.Transform transform7 = bone7.transform

		        UnityEngine.Vector3 position5 = bone7.position
		        System.Single single5 = position5.z

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single6 = vector3.z
		        bone5.axis.z = single6
		        RootMotion.FinalIK.IKSolver/Bone[] bones8 = this.bones
		        RootMotion.FinalIK.IKSolver/Bone bone8 = bones8[local2]
		        System.Single length2 = bone8.length
		        this.chainLength = length2
		    endif
            

		    if ( == 0)
                goto INSN_184F6169E
            endif
		    UnityEngine.Vector3[] solverLocalPositions = this.solverLocalPositions

		    UnityEngine.Quaternion parentSolverRotation = length.GetParentSolverRotation()

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()
		    RootMotion.FinalIK.IKSolver/Bone[] bones9 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone9 = bones9[local2]
		    UnityEngine.Transform transform8 = bone9.transform

		    UnityEngine.Vector3 position6 = bone9.position

		    UnityEngine.Vector3 parentSolverPosition = bone9.GetParentSolverPosition()

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    System.Int32 0 = 0
		    System.Single single7 = vector32.z
		    solverLocalPositions[1] = single7
		    RootMotion.FinalIK.IKSolver/Bone[] bones10 = this.bones

		    INSN_184F6169E:
		    local2 += 1
		    local3 = local2
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void OnPostSolve()

		if ( != 0)
		    RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		    RootMotion.FinalIK.IKSolver/Bone local2 = bones[0]
		    UnityEngine.Transform transform = local2.transform
		    System.Single single = local2.solverPosition.z

		    transform.set_position()
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		    ulong local7 = 0

		    while (local7 < bones2.Length)
		        System.Int32 length = bones2.Length
		        System.Int32 local9 = length - 1

		        if (local7 < local9)
		            RootMotion.FinalIK.IKSolver/Bone bone = bones2[local7]
		            UnityEngine.Transform transform2 = bone.transform
		            UnityEngine.Quaternion solverRotation = bone.solverRotation

		            transform2.rotation = solverRotation
		        endif
                
		        local7 += 1
		    endwhile
            
		    goto INSN_184F6114B
            

		    bones2.MapToSolverPositions()

		    INSN_184F6114B:

		    UnityEngine.Vector3 localDirection = .localDirection
		    System.Single single2 = localDirection.z
		    this.lastLocalDirection.z = single2
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void Solve(UnityEngine.Vector3 targetPosition)
		System.Single single = targetPosition.z

		this.ForwardReach()
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		RootMotion.FinalIK.IKSolver/Bone local5 = bones[0]
		UnityEngine.Transform transform = local5.transform

		UnityEngine.Vector3 position = .position
		System.Single single2 = position.z
		ulong local10 = 0

		if ( == local10)

		    this.BackwardReachUnlimited()
		    return
		endif
        

		this.BackwardReachLimited()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void ForwardReach(UnityEngine.Vector3 position)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		System.Int32 length = bones.Length
		System.Int32 local4 = length - 1
		RootMotion.FinalIK.IKSolver/Bone bone = bones[local4]
		System.Single iKPositionWeight = this.IKPositionWeight
		System.Single single = bone.solverPosition.z

		System.Single single2 = UnityEngine.Mathf.Clamp01(iKPositionWeight) //(Single value)
		ulong local11 = 0
		bone.solverPosition.z = single
		System.Boolean[] limitedBones = this.limitedBones

		while (local11 < limitedBones.Length)
		    local11 += 1
		    local11. = 0
		    System.Boolean[] limitedBones2 = this.limitedBones
		endwhile
        
		RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		System.Int32 length2 = bones2.Length

		if (length2 <= -1)
            goto INSN_184F5FB68
        endif
		RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		System.Int32 length3 = bones3.Length
		RootMotion.FinalIK.IKSolver/Bone bone2 = bones3[length2]
		length2 += 1
		RootMotion.FinalIK.IKSolver/Bone bone3 = bones3[length2]

		if ( == 0)
            goto INSN_184F5FAA5
        endif

		INSN_184F5FAA5:

		UnityEngine.Vector3 normalized = bones3.normalized
		System.Single single3 = normalized.z
		System.Int32 local26 = length2 + 1
		bone2.solverPosition.z = single3

		this.LimitForward(length2, local26) //(Int32 rotateBone, Int32 limitBone)

		INSN_184F5FB68:
		ulong local29 = 0
		ulong local30 = 0

		this.LimitForward(local30, local29) //(Int32 rotateBone, Int32 limitBone)
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void SolverMove(System.Int32 index, UnityEngine.Vector3 offset)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones

		while (index < bones.Length)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[index]
		    System.Single single = offset.z
		    System.Single single2 = bone.solverPosition.z
		    index += 1
		    bone.solverPosition.z = single
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void SolverRotate(System.Int32 index, UnityEngine.Quaternion rotation, System.Boolean recursive)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones

		while (index < bones.Length)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[index]
		    UnityEngine.Quaternion solverRotation = bone.solverRotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		    bone.solverRotation = constant8

		    if (recursive != False)
		        RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		        index += 1
		    endwhile
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void SolverRotateChildren(System.Int32 index, UnityEngine.Quaternion rotation)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		System.Int32 local4 = index + 1

		while (local4 < bones.Length)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local4]
		    UnityEngine.Quaternion solverRotation = bone.solverRotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		    local4 += 1
		    bone.solverRotation = constant8
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void SolverMoveChildrenAroundPoint(System.Int32 index, UnityEngine.Quaternion rotation)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		System.Int32 local4 = index + 1

		while (local4 < bones.Length)
		    System.Int32 length = bones.Length
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local4]
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones[index]

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single = vector3.z
		    local4 += 1
		    bone.solverPosition.z = single
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	UnityEngine.Quaternion GetParentSolverRotation(System.Int32 index)
		  = index.

		[instruction error - managed method being called is null]

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		      = index.
		      = boolean.

		    [instruction error - managed method being called is null]

		    UnityEngine.Quaternion rotation = .rotation
		    this. = constant22
		    return this
		endif
        
		ulong local9 = 0

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		  = local9.
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	UnityEngine.Vector3 GetParentSolverPosition(System.Int32 index)
		  = index.

		[instruction error - managed method being called is null]

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		      = index.
		      = boolean.

		    [instruction error - managed method being called is null]

		    UnityEngine.Vector3 position = .position
		else
		    ulong local9 = 0

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		endif
        
		System.Single single = zero.z
		this. = single
		return this
		  = local9.
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	UnityEngine.Quaternion GetLimitedRotation(System.Int32 index, UnityEngine.Quaternion q, System.Boolean& changed)
		System.Single local4 = q.x

		UnityEngine.Quaternion parentSolverRotation = this.GetParentSolverRotation(index) //(Int32 index)

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		  = index.

		RootMotion.FinalIK.RotationLimit rotationLimit = .rotationLimit

		UnityEngine.Quaternion limitedLocalRotation = .GetLimitedLocalRotation()

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		this. = constant23
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void LimitForward(System.Int32 rotateBone, System.Int32 limitBone)

		if ( != 0)
		    RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[limitBone]

		    RootMotion.FinalIK.RotationLimit rotationLimit = bone.rotationLimit
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(rotationLimit, local8) //(Object x, Object y)

		    if (boolean == False)
		        RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		        System.Int32 length = bones2.Length
		        System.Int32 local12 = length - 1
		        RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[local12]
		        System.Int32 length2 = bones2.Length

		        if (rotateBone < length2)
		            System.Boolean[] limitedBones = this.limitedBones

		            if ( == 0)
		                RootMotion.FinalIK.IKSolver/Bone bone3 = bones2[rotateBone]
		                System.Single single = bone3.axis.z
		                UnityEngine.Quaternion solverRotation = bone3.solverRotation

		                UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		                RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		                System.Int32 length3 = bones3.Length
		                System.Int32 local24 = rotateBone + 1
		                RootMotion.FinalIK.IKSolver/Bone bone4 = bones3[local24]
		                RootMotion.FinalIK.IKSolver/Bone bone5 = bones3[rotateBone]
		                System.Single single2 = vector3.z

		                UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		                RootMotion.FinalIK.IKSolver/Bone[] bones4 = this.bones
		                System.Int32 length4 = bones4.Length

		                if (rotateBone < length4)
		                    RootMotion.FinalIK.IKSolver/Bone bone6 = bones4[rotateBone]

		                    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		                    bone6.solverRotation = constant34
		                endif
                        
		                rotateBone += 1
		            endif
                    
		            RootMotion.FinalIK.IKSolver/Bone bone7 = bones2[limitBone]
		            UnityEngine.Quaternion solverRotation2 = bone7.solverRotation
		            rotateBone = limitBone

		            UnityEngine.Quaternion limitedRotation = bones2.GetLimitedRotation()
		            RootMotion.FinalIK.IKSolver/Bone[] bones5 = this.bones
		            System.Int32 length5 = bones5.Length
		            System.Int32 local47 = length5 - 1
		            RootMotion.FinalIK.IKSolver/Bone bone8 = bones5[limitBone]
		            bone8.solverRotation = constant41
		            System.Boolean[] limitedBones2 = this.limitedBones
		            RootMotion.FinalIK.IKSolver/Bone bone9 = bones5[limitBone]
		            UnityEngine.Quaternion solverRotation3 = bone9.solverRotation

		            UnityEngine.Quaternion quaternion3 = RootMotion.QuaTools.FromToRotation()
		            RootMotion.FinalIK.IKSolver/Bone[] bones6 = this.bones
		            RootMotion.FinalIK.IKSolver/Bone bone10 = bones6[limitBone]
		            bone10.solverRotation = constant41

		            this.SolverRotateChildren()

		            this.SolverMoveChildrenAroundPoint()
		            RootMotion.FinalIK.IKSolver/Bone[] bones7 = this.bones
		            System.Int32 length6 = bones7.Length
		            System.Int32 local63 = length6 - 1
		            RootMotion.FinalIK.IKSolver/Bone bone11 = bones7[local63]
		            RootMotion.FinalIK.IKSolver/Bone bone12 = bones7[rotateBone]
		            System.Single single3 = bone12.solverPosition.z
		            System.Single single4 = bone11.solverPosition.z
		            System.Single single5 = bone12.solverPosition.z

		            UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.FromToRotation()
		            RootMotion.FinalIK.IKSolver/Bone[] bones8 = this.bones

		            while (rotateBone < bones8.Length)
		                RootMotion.FinalIK.IKSolver/Bone bone13 = bones8[rotateBone]
		                UnityEngine.Quaternion solverRotation4 = bone13.solverRotation

		                UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()
		                bone13.solverRotation = constant67
		                RootMotion.FinalIK.IKSolver/Bone[] bones9 = this.bones
		                rotateBone += 1

		                if (bones9 == 0)
		                endwhile
                        
		                goto INSN_184F6070B
                        

		                INSN_184F6070B:

		                this.SolverMoveChildrenAroundPoint()
		                RootMotion.FinalIK.IKSolver/Bone[] bones10 = this.bones
		                System.Int32 length7 = bones10.Length
		                System.Int32 local81 = length7 - 1
		                RootMotion.FinalIK.IKSolver/Bone bone14 = bones10[local81]
		                System.Single single6 = bone14.solverPosition.z

		                while (rotateBone < bones10.Length)
		                    RootMotion.FinalIK.IKSolver/Bone bone15 = bones10[rotateBone]
		                    System.Single single7 = bone15.solverPosition.z
		                    rotateBone += 1
		                    bone15.solverPosition.z = single7
		                    RootMotion.FinalIK.IKSolver/Bone[] bones11 = this.bones

		                    if (bones11 == 0)
		                    endwhile
                            
		                    goto INSN_184F6048D
                            
		                    limitBone. = 1
		                endif
                        
		            endif
                    
		            return
		            throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void BackwardReach(UnityEngine.Vector3 position)
		ulong local2 = 0
		System.Single single = position.z

		if ( == local2)

		    this.BackwardReachUnlimited()
		    return
		endif
        

		this.BackwardReachLimited()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void BackwardReachUnlimited(UnityEngine.Vector3 position)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		RootMotion.FinalIK.IKSolver/Bone local3 = bones[0]
		System.Single single = position.z
		local3.solverPosition.z = single
		RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones

		while (1 < bones2.Length)
		    System.Int32 length = bones2.Length
		    RootMotion.FinalIK.IKSolver/Bone bone = bones2[]
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[]

		    if ( != 0)
		    endif
            

		    UnityEngine.Vector3 normalized = bones2.normalized
		    System.Single single2 = normalized.z
		     += 1
		    bone.solverPosition.z = single2
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		endwhile
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void BackwardReachLimited(UnityEngine.Vector3 position)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		RootMotion.FinalIK.IKSolver/Bone local3 = bones[0]
		System.Single single = position.z
		ulong local5 = 0
		local3.solverPosition.z = single
		RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		System.Int32 length = bones2.Length

		if (local5 < length)
		    System.Int32 length2 = bones2.Length
		    System.Int32 1 = 1
		    RootMotion.FinalIK.IKSolver/Bone bone = bones2[]
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[local5]

		    if ( != local5)
		    endif
            

		    UnityEngine.Vector3 normalized = bones2.normalized
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone3 = bones3[local5]

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.IKSolver/Bone[] bones4 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone4 = bones4[local5]
		    System.Single single2 = bone4.solverPosition.z
		    System.Single single3 = vector3.z

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		    RootMotion.FinalIK.IKSolver/Bone[] bones5 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone5 = bones5[local5]

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.IKSolver/Bone[] bones6 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone6 = bones6[local5]

		    RootMotion.FinalIK.RotationLimit rotationLimit = bone6.rotationLimit
		    ulong local40 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(rotationLimit, local40) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_184F5F25A
            endif

		    UnityEngine.Quaternion limitedRotation = rotationLimit.GetLimitedRotation()

		    INSN_184F5F25A:
		    RootMotion.FinalIK.IKSolver/Bone[] bones7 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone7 = bones7[local5]

		    UnityEngine.Quaternion quaternion3 = RootMotion.QuaTools.FromToRotation()
		    RootMotion.FinalIK.IKSolver/Bone[] bones8 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone8 = bones8[local5]
		    bone8.solverRotation = constant34

		    this.SolverRotateChildren()
		    RootMotion.FinalIK.IKSolver/Bone[] bones9 = this.bones
		    System.Int32 length3 = bones9.Length
		    RootMotion.FinalIK.IKSolver/Bone bone9 = bones9[]
		    RootMotion.FinalIK.IKSolver/Bone bone10 = bones9[local5]
		    System.Single single4 = bone10.solverPosition.z
		    UnityEngine.Vector3[] solverLocalPositions = this.solverLocalPositions
		    UnityEngine.Quaternion solverRotation = bone10.solverRotation

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single5 = vector32.z
		    local5 += 1
		    bone9.solverPosition.z = single5
		    RootMotion.FinalIK.IKSolver/Bone[] bones10 = this.bones
		endif
        

		while (local5 < bones2.Length)
		    RootMotion.FinalIK.IKSolver/Bone bone11 = bones2[local5]
		    UnityEngine.Quaternion solverRotation2 = bone11.solverRotation

		    UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		    System.Single single6 = forward.z

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single7 = vector33.z
		    RootMotion.FinalIK.IKSolver/Bone[] bones11 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone12 = bones11[local5]
		    UnityEngine.Quaternion solverRotation3 = bone12.solverRotation

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    System.Single single8 = up.z

		    UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single9 = vector34.z

		    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.LookRotation()
		    local5 += 1
		    bone11.solverRotation = constant64
		    RootMotion.FinalIK.IKSolver/Bone[] bones12 = this.bones

		    if (bones12 == 0)
		    endwhile
            
		    goto INSN_184F5F54F
            

		    INSN_184F5F54F:
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void MapToSolverPositions()
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		RootMotion.FinalIK.IKSolver/Bone local2 = bones[0]
		UnityEngine.Transform transform = local2.transform
		System.Single single = local2.solverPosition.z

		transform.set_position()
		RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		ulong local7 = 0
		System.Int32 length = bones2.Length

		if (local7 < length)
		    System.Int32 length2 = bones2.Length

		    if ( == 0)
		        System.Int32 1 = 1
		        RootMotion.FinalIK.IKSolver/Bone bone = bones2[]
		        RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[local7]
		        System.Single single2 = bone.solverPosition.z

		        bone2.Swing()
		    else
		        System.Int32 1 = 1
		        RootMotion.FinalIK.IKSolver/Bone bone3 = bones2[]
		        RootMotion.FinalIK.IKSolver/Bone bone4 = bones2[local7]
		        System.Single single3 = bone3.solverPosition.z

		        bone4.Swing2D()
		    endif
            
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		    local7 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void MapToSolverPositionsLimited()
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		RootMotion.FinalIK.IKSolver/Bone local2 = bones[0]
		UnityEngine.Transform transform = local2.transform
		System.Single single = local2.solverPosition.z

		transform.set_position()
		RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		ulong local7 = 0

		while (local7 < bones2.Length)
		    System.Int32 length = bones2.Length
		    System.Int32 local9 = length - 1

		    if (local7 < local9)
		        RootMotion.FinalIK.IKSolver/Bone bone = bones2[local7]
		        UnityEngine.Transform transform2 = bone.transform
		        UnityEngine.Quaternion solverRotation = bone.solverRotation

		        transform2.rotation = solverRotation
		    endif
            
		    local7 += 1
		endwhile
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIK
	System.Void .ctor()
		ulong local1 = 0
		System.Boolean[] local2 = new System.Boolean[local1]
		this.limitedBones = local2
		ulong local3 = 0
		UnityEngine.Vector3[] local4 = new UnityEngine.Vector3[local3]
		this.solverLocalPositions = local4
		this.maxIterations = 4
		ulong local5 = 0
		this.useRotationLimits = True
		RootMotion.FinalIK.IKSolver/Bone[] local6 = new RootMotion.FinalIK.IKSolver/Bone[local5]
		this.bones = local6

		base..ctor()
		return


