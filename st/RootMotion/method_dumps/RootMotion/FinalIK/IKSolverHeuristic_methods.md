Type: IKSolverHeuristic


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Boolean SetChain(UnityEngine.Transform[] hierarchy, UnityEngine.Transform root)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones

		if (bones != 0)
		    System.Int32 length = hierarchy.Length

		    if (bones.Length == length)
                goto INSN_1837AE945
            endif
		else
		endif
        
		RootMotion.FinalIK.IKSolver/Bone[] local5 = new RootMotion.FinalIK.IKSolver/Bone[bones]
		this.bones = local5

		INSN_1837AE945:
		ulong local6 = 0

		if (local6 >= )
            goto INSN_1837AE9EA
        endif
		RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones

		if ("{il2cpp array field local7->}" != 0)
            goto INSN_1837AE9BA
        endif
		RootMotion.FinalIK.IKSolver/Bone bone = new RootMotion.FinalIK.IKSolver/Bone()

		bone..ctor()
		throw new System.IndexOutOfRangeException()
		RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones

		INSN_1837AE9BA:
		RootMotion.FinalIK.IKSolver/Bone bone2 = bones3[local6]
		UnityEngine.Transform transform = hierarchy[local6]
		bone2.transform = transform
		local6 += 1

		INSN_1837AE9EA:

		base.Initiate()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Void AddBone(UnityEngine.Transform bone)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		System.Int32 length = bones.Length
		length += 1
		UnityEngine.Transform[] local4 = new UnityEngine.Transform[length]
		RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		ulong local6 = 0

		while (local6 < bones2.Length)
		    RootMotion.FinalIK.IKSolver/Bone local7 = bones2[]
		    UnityEngine.Transform transform = local7.transform

		    if (transform != 0)

		        if (bones2 == 0)
                    goto INSN_1837AD725
                endif
		    endif
            
		    local6.m_value = transform
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		    local6 += 1
		endwhile
        

		if (bone == 0)
            goto INSN_1837AD6CF
        endif

		if (bones3 == 0)
            goto INSN_1837AD755
        endif

		INSN_1837AD6CF:
		System.Int32 length2 = local4.Length
		System.Int32 local11 = length2 - 1
		local11 += 4
		local11.m_value = bone
		UnityEngine.Transform root = this.root

		System.Boolean boolean = this.SetChain(local4, root) //(Transform[] hierarchy, Transform root)
		return
		throw new System.NullReferenceException()

		INSN_1837AD725:

		INSN_1837AD755:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Void StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		ulong local2 = 0

		while (local2 < bones.Length)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local2]

		    bone.StoreDefaultLocalState()
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Void FixTransforms()

		if ( != 0)
		    ulong local1 = 0

		    if (local1 < )
		        RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		        ulong local3 = 0

		        while (local3 < bones.Length)
		            RootMotion.FinalIK.IKSolver/Bone bone = bones[local3]

		            bone.FixTransform()
		            RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		            local3 += 1
		        endwhile
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Boolean IsValid(System.String& message)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		ulong local3 = 0
		ulong local4 = 0

		if (bones.Length != local4)

		    System.Int32 minBones = this.minBones
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		    System.Int32 length = bones2.Length

		    if (local3 < length)
		        RootMotion.FinalIK.IKSolver/Bone bone = bones2[local3]
		        UnityEngine.Transform transform = bone.transform
		        ulong local11 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local11) //(Object x, Object y)

		        if (boolean == False)
		            boolean += 1
		        endif
                
		        message. = "One of the Bones is null."
		        ulong local13 = 0
		        return local13
		    endif
            
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones

		    UnityEngine.Transform transform2 = RootMotion.FinalIK.IKSolver.ContainsDuplicateBone(bones3) //(Bone[] bones)
		    ulong local18 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(transform2, local18) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_1837AE7D2
            endif

		    System.Boolean allowCommonParent = this.allowCommonParent

		    if (allowCommonParent != False)
                goto INSN_1837AE66A
            endif
		    RootMotion.FinalIK.IKSolver/Bone[] bones4 = this.bones

		    System.Boolean boolean3 = RootMotion.FinalIK.IKSolver.HierarchyIsValid(bones4) //(Bone[] bones)

		    if (boolean3 != False)
                goto INSN_1837AE66A
            endif
		    message. = "Invalid bone hierarchy detected. IK requires for it's bones to be parented to each other in descending order."

		    INSN_1837AE66A:

		    System.Boolean boneLengthCanBeZero = this.boneLengthCanBeZero

		    if (boneLengthCanBeZero != False)
                goto INSN_1837AE7CB
            endif
		    RootMotion.FinalIK.IKSolver/Bone[] bones5 = this.bones
		    System.Int32 length2 = bones5.Length

		    if (local3 >= length2)
                goto INSN_1837AE7CB
            endif
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones5[local3]
		    UnityEngine.Transform transform3 = bone2.transform

		    UnityEngine.Vector3 position = bones5.position
		    RootMotion.FinalIK.IKSolver/Bone[] bones6 = this.bones
		    System.Single single = position.z
		    single += 1
		    RootMotion.FinalIK.IKSolver/Bone bone3 = bones6[single]
		    UnityEngine.Transform transform4 = bone3.transform

		    UnityEngine.Vector3 position2 = bones6.position

		    System.Single magnitude = bones6.magnitude

		    if (transform4 == 0)
                goto INSN_1837AE7B0
            endif
		    RootMotion.FinalIK.IKSolver/Bone[] bones7 = this.bones
		    local3 += 1

		    INSN_1837AE7B0:

		    System.String string = bones7.ToString()

		    INSN_1837AE7CB:

		    INSN_1837AE7D2:

		    System.String name = transform2.name

		    System.String string2 = System.String.Concat(name, " is represented multiple times in the Bones.") //(String str0, String str1)
		    message. = string2

		    System.Int32 minBones2 = this.minBones

		    System.String string3 = this.ToString()

		    System.String string4 = System.String.Concat("IK chain has less than ", string3, " Bones.") //(String str0, String str1, String str2)
		    message. = string4
		endif
        
		message. = "IK chain has no Bones."
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	RootMotion.FinalIK.IKSolver/Point[] GetPoints()
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		return bones



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	RootMotion.FinalIK.IKSolver/Point GetPoint(UnityEngine.Transform transform)
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		ulong local3 = 0

		while (local3 < bones.Length)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local3]
		    UnityEngine.Transform transform = bone.transform

		    System.Boolean boolean = UnityEngine.Object.op_Equality(transform, transform) //(Object x, Object y)
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones

		    if (boolean == False)
		        local3 += 1
		    endwhile
            
		    goto INSN_1837AD8FB
            
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[local3]
		    return bone2

		    INSN_1837AD8FB:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Int32 get_minBones()
		return 2



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Boolean get_boneLengthCanBeZero()
		return True



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Boolean get_allowCommonParent()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Void OnInitiate()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Void InitiateBones()
		ulong local1 = 0
		ulong local2 = 0
		RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		this.chainLength = local2

		while (local2 < bones.Length)
		    System.Int32 length = bones.Length
		    System.Int32 local5 = length - 1
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local2]
		    UnityEngine.Transform transform = bone.transform

		    UnityEngine.Quaternion rotation = bones.rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		    System.Int32 length2 = bones2.Length
		    System.Int32 local15 = length2 - 1
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones2[local15]
		    UnityEngine.Transform transform2 = bone2.transform

		    UnityEngine.Vector3 position = local15.position
		    System.Single single = position.z
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone local22 = bones3[0]
		    UnityEngine.Transform transform3 = local22.transform

		    UnityEngine.Vector3 position2 = local22.position
		    System.Single single2 = position2.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single3 = vector3.z
		    bone.axis.z = single3

		    UnityEngine.Vector3 position3 = local22.position
		    System.Single single4 = position3.z
		    RootMotion.FinalIK.IKSolver/Bone[] bones4 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone3 = bones4[]
		    UnityEngine.Transform transform4 = bone3.transform

		    UnityEngine.Vector3 position4 = bone3.position
		    System.Single single5 = position4.z

		    System.Single magnitude = .magnitude
		    RootMotion.FinalIK.IKSolver/Bone[] bones5 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone4 = bones5[bone]
		    System.Single length3 = bone4.length
		    this.chainLength = length3
		    RootMotion.FinalIK.IKSolver/Bone bone5 = bones5[]
		    UnityEngine.Transform transform5 = bone5.transform

		    UnityEngine.Vector3 position5 = bone5.position
		    System.Single single6 = position5.z
		    RootMotion.FinalIK.IKSolver/Bone[] bones6 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone6 = bones6[bone]
		    UnityEngine.Transform transform6 = bone6.transform

		    UnityEngine.Quaternion rotation2 = bone5.rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()
		    RootMotion.FinalIK.IKSolver/Bone[] bones7 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone7 = bones7[bone]
		    UnityEngine.Transform transform7 = bone7.transform

		    UnityEngine.Vector3 position6 = bone7.position

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single7 = vector32.z
		    bone6.axis.z = single7
		    RootMotion.FinalIK.IKSolver/Bone[] bones8 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone bone8 = bones8[bone]

		    RootMotion.FinalIK.RotationLimit rotationLimit = bone8.rotationLimit
		    ulong local73 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(rotationLimit, local73) //(Object x, Object y)

		    if (boolean != False)

		        if (this.XY != False)
		            RootMotion.FinalIK.IKSolver/Bone[] bones9 = this.bones
		            RootMotion.FinalIK.IKSolver/Bone bone9 = bones9[bone]

		            RootMotion.FinalIK.RotationLimit rotationLimit2 = bone9.rotationLimit

		            if (rotationLimit2 == 0)
		                RootMotion.FinalIK.IKSolver/Bone[] bones10 = this.bones
		                RootMotion.FinalIK.IKSolver/Bone bone10 = bones10[bone]
		                UnityEngine.Transform transform8 = bone10.transform
		                ulong local83 = 0

		                RootMotion.Warning.Log("Only Hinge Rotation Limits should be used on 2D IK solvers.", transform8, local83) //(String message, Transform context, Boolean logInEditMode)
		            endif
                    
		            RootMotion.FinalIK.IKSolver/Bone[] bones11 = this.bones
		            RootMotion.FinalIK.IKSolver/Bone bone11 = bones11[bone]

		            RootMotion.FinalIK.RotationLimit rotationLimit3 = bone11.rotationLimit

		            rotationLimit3.Disable()
		        endif
                
		        RootMotion.FinalIK.IKSolver/Bone[] bones12 = this.bones
		        local2 += 1
		    endwhile
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	UnityEngine.Vector3 get_localDirection()
		UnityEngine.Vector3 iKPosition = this.IKPosition

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		  = single.

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z

		UnityEngine.Vector3 vector3 = .InverseTransformDirection(iKPosition) //(Vector3 direction)
		System.Single single3 = vector3.z
		this. = single3
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Single get_positionOffset()

		UnityEngine.Vector3 localDirection = .localDirection
		System.Single single = this.lastLocalDirection.z
		System.Single single2 = localDirection.z
		return 



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	UnityEngine.Vector3 GetSingularityOffset()
		ulong local2 = 0

		System.Boolean boolean = il2cppMethodInfo.SingularityDetected()

		if (boolean != False)
		    //UNKNOWN CLASS OFFSET READ HERE

		    UnityEngine.Vector3 position = il2cppMethodInfo.position
		    ulong local7 = 0

		    UnityEngine.Vector3 normalized = il2cppMethodInfo.normalized

		    if ("{il2cpp array field il2cppMethodInfo->}" != 0)
		          = local2.

		        RootMotion.FinalIK.RotationLimit rotationLimit = il2cppMethodInfo.rotationLimit
		        ulong local13 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(rotationLimit, local13) //(Object x, Object y)

		        if (boolean2 != False)
		              = local13.

		            RootMotion.FinalIK.RotationLimit rotationLimit2 = rotationLimit.rotationLimit

		            if (rotationLimit2 != 0)
		                System.IntPtr m_CachedPtr = rotationLimit2.m_CachedPtr

		                UnityEngine.Quaternion rotation = rotationLimit2.rotation
		                  = m_CachedPtr.

		                RootMotion.FinalIK.RotationLimit rotationLimit3 = rotationLimit2.rotationLimit

		                UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		            endif
                    

		            UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		              = local7.
		              = vector32.
		            System.Single single = vector32.z
		            this. = single
		            return this
		        endif
                

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        System.Single single2 = zero.z
		        this. = single2
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Boolean SingularityDetected()
		ulong local1 = 0

		if ( != local1)
		    RootMotion.FinalIK.IKSolver/Bone[] bones = this.bones
		    System.Int32 length = bones.Length
		    System.Int32 local4 = length - 1
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local4]
		    UnityEngine.Transform transform = bone.transform

		    UnityEngine.Vector3 position = local4.position
		    RootMotion.FinalIK.IKSolver/Bone[] bones2 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone local11 = bones2[0]
		    UnityEngine.Transform transform2 = local11.transform

		    UnityEngine.Vector3 position2 = local11.position
		    RootMotion.FinalIK.IKSolver/Bone[] bones3 = this.bones
		    RootMotion.FinalIK.IKSolver/Bone local18 = bones3[0]
		    UnityEngine.Transform transform3 = local18.transform

		    UnityEngine.Vector3 position3 = local11.position

		    System.Single magnitude = local11.magnitude

		    System.Single magnitude2 = local11.magnitude

		    if (magnitude2 <= magnitude)
		        RootMotion.FinalIK.IKSolver/Bone[] bones4 = this.bones
		        System.Single chainLength = this.chainLength
		        System.Int32 length2 = bones4.Length
		        RootMotion.FinalIK.IKSolver/Bone bone2 = bones4[local11]
		        System.Single length3 = bone2.length
		        System.Single local32 = length3 * 0.1

		        if (chainLength <= magnitude)

		            if (chainLength != magnitude)

		                if (chainLength != magnitude)

		                    if (magnitude2 <= magnitude)
		                        return True
		                    endif
                            
		                    ulong local34 = 0
		                    return local34
		                    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverHeuristic
	System.Void .ctor()
		this.maxIterations = 4
		ulong local1 = 0
		this.useRotationLimits = True
		RootMotion.FinalIK.IKSolver/Bone[] local2 = new RootMotion.FinalIK.IKSolver/Bone[local1]
		this.bones = local2

		base..ctor()
		return


