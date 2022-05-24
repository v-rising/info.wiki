Type: IKSolverLookAt


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SetLookAtWeight(System.Single weight)
		ulong local2 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local2, 1) //(Single value, Single min, Single max)
		this.IKPositionWeight = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SetLookAtWeight(System.Single weight, System.Single bodyWeight)
		ulong local4 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local4, 1) //(Single value, Single min, Single max)
		this.IKPositionWeight = single
		ulong local7 = 0
		single = bodyWeight

		System.Single single2 = UnityEngine.Mathf.Clamp(single, local7, 1) //(Single value, Single min, Single max)
		this.bodyWeight = single2
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SetLookAtWeight(System.Single weight, System.Single bodyWeight, System.Single headWeight)
		ulong local5 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local5, 1) //(Single value, Single min, Single max)
		this.IKPositionWeight = single
		ulong local8 = 0
		single = bodyWeight

		System.Single single2 = UnityEngine.Mathf.Clamp(single, local8, 1) //(Single value, Single min, Single max)
		this.bodyWeight = single2
		ulong local11 = 0
		single2 = headWeight

		System.Single single3 = UnityEngine.Mathf.Clamp(single2, local11, 1) //(Single value, Single min, Single max)
		this.headWeight = single3
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SetLookAtWeight(System.Single weight, System.Single bodyWeight, System.Single headWeight, System.Single eyesWeight)
		ulong local6 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local6, 1) //(Single value, Single min, Single max)
		this.IKPositionWeight = single
		single = bodyWeight
		ulong local9 = 0

		System.Single single2 = UnityEngine.Mathf.Clamp(single, local9, 1) //(Single value, Single min, Single max)
		this.bodyWeight = single2
		single2 = headWeight
		ulong local12 = 0

		System.Single single3 = UnityEngine.Mathf.Clamp(single2, local12, 1) //(Single value, Single min, Single max)
		this.headWeight = single3

		System.Single single4 = UnityEngine.Mathf.Clamp()
		this.eyesWeight = single4
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SetLookAtWeight(System.Single weight, System.Single bodyWeight, System.Single headWeight, System.Single eyesWeight, System.Single clampWeight)
		ulong local7 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local7, 1) //(Single value, Single min, Single max)
		this.IKPositionWeight = single
		single = bodyWeight
		ulong local10 = 0

		System.Single single2 = UnityEngine.Mathf.Clamp(single, local10, 1) //(Single value, Single min, Single max)
		this.bodyWeight = single2
		single2 = headWeight
		ulong local13 = 0

		System.Single single3 = UnityEngine.Mathf.Clamp(single2, local13, 1) //(Single value, Single min, Single max)
		this.headWeight = single3

		System.Single single4 = UnityEngine.Mathf.Clamp()
		this.eyesWeight = single4

		System.Single single5 = UnityEngine.Mathf.Clamp()
		this.clampWeight = single5
		this.clampWeightHead = single5
		this.clampWeightEyes = single5
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SetLookAtWeight(System.Single weight, System.Single bodyWeight, System.Single headWeight, System.Single eyesWeight, System.Single clampWeight, System.Single clampWeightHead, System.Single clampWeightEyes)
		ulong local9 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local9, 1) //(Single value, Single min, Single max)
		this.IKPositionWeight = single
		single = bodyWeight
		ulong local12 = 0

		System.Single single2 = UnityEngine.Mathf.Clamp(single, local12, 1) //(Single value, Single min, Single max)
		this.bodyWeight = single2
		single2 = headWeight
		ulong local15 = 0

		System.Single single3 = UnityEngine.Mathf.Clamp(single2, local15, 1) //(Single value, Single min, Single max)
		this.headWeight = single3

		System.Single single4 = UnityEngine.Mathf.Clamp()
		this.eyesWeight = single4

		System.Single single5 = UnityEngine.Mathf.Clamp()
		this.clampWeight = single5

		System.Single single6 = UnityEngine.Mathf.Clamp()
		this.clampWeightHead = single6

		System.Single single7 = UnityEngine.Mathf.Clamp()
		this.clampWeightEyes = single7
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine
		ulong local2 = 0

		while (local2 < spine.Length)
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine[local2]

		    lookAtBone.StoreDefaultLocalState()
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine2 = this.spine
		    local2 += 1
		endwhile
        
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes = this.eyes

		if (local2 < eyes.Length)
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone2 = eyes[local2]

		    lookAtBone2.StoreDefaultLocalState()
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes2 = this.eyes
		    local2 += 1

		    if (eyes2 == 0)
		    endwhile
            
		    goto INSN_1837B408D
            
		else
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone head = this.head

		    if (head != 0)
		        UnityEngine.Transform transform = head.transform
		        ulong local13 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local13) //(Object x, Object y)

		        if (boolean != False)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone head2 = this.head

		            head2.StoreDefaultLocalState()
		        endif
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void FixTransforms()

		if ( != 0)
		    ulong local1 = 0

		    if (local1 < )
		        RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine
		        ulong local3 = 0

		        while (local3 < spine.Length)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine[local3]

		            lookAtBone.FixTransform()
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine2 = this.spine
		            local3 += 1
		        endwhile
                
		        RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes = this.eyes

		        if (local3 < eyes.Length)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone2 = eyes[local3]

		            lookAtBone2.FixTransform()
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes2 = this.eyes
		            local3 += 1

		            if (eyes2 == 0)
		            endwhile
                    
		            goto INSN_1837B1D14
                    
		        else
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone head = this.head

		            if (head != 0)
		                UnityEngine.Transform transform = head.transform
		                ulong local14 = 0

		                System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local14) //(Object x, Object y)

		                if (boolean != False)
		                    RootMotion.FinalIK.IKSolverLookAt/LookAtBone head2 = this.head

		                    head2.FixTransform()
		                endif
                        
		            endif
                    
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Boolean IsValid(System.String& message)
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine

		if (spine != 0)
		    ulong local3 = 0

		    if (spine.Length != local3)

		        while (local3 < spine.Length)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine[local3]

		            if (lookAtBone == 0)
                        goto INSN_1837B28C5
                    endif
		            UnityEngine.Transform transform = lookAtBone.transform
		            ulong local7 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local7) //(Object x, Object y)

		            if (boolean != False)
                        goto INSN_1837B28C5
                    endif
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine2 = this.spine
		            local3 += 1
		        endwhile
                

		        if (this.head == local3)
                    goto INSN_1837B28B2
                endif
		        RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes = this.eyes

		        if (eyes == 0)
                    goto INSN_1837B27F5
                endif

		        if (eyes.Length == local3)
                    goto INSN_1837B27C1
                endif

		        if (local3 < eyes.Length)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone2 = eyes[local3]

		            if (lookAtBone2 == 0)
                        goto INSN_1837B27F5
                    endif
		            UnityEngine.Transform transform2 = lookAtBone2.transform
		            ulong local14 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform2, local14) //(Object x, Object y)

		            if (boolean2 != False)
                        goto INSN_1837B27F5
                    endif
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes2 = this.eyes
		            local3 += 1

		            if (eyes2 == 0)
		            endwhile
                    
		            goto INSN_1837B27C1
                    
		        else
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine3 = this.spine

		            if (spine3.Length == 0)

		                System.Boolean headIsEmpty = this.headIsEmpty

		                if (headIsEmpty != False)
		                    RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes3 = this.eyes

		                    if (eyes3.Length == 0)

		                        INSN_1837B27F5:
		                        message. = "IKSolverLookAt eyes setup is invalid. Can't initiate solver."
		                    else
		                        RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine4 = this.spine

		                        UnityEngine.Transform transform3 = RootMotion.FinalIK.IKSolver.ContainsDuplicateBone(spine4) //(Bone[] bones)
		                        ulong local25 = 0

		                        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(transform3, local25) //(Object x, Object y)

		                        if (boolean3 == False)
		                            RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes4 = this.eyes

		                            UnityEngine.Transform transform4 = RootMotion.FinalIK.IKSolver.ContainsDuplicateBone(eyes4) //(Bone[] bones)
		                            ulong local31 = 0

		                            System.Boolean boolean4 = UnityEngine.Object.op_Inequality(transform4, local31) //(Object x, Object y)

		                            if (boolean4 == False)
		                            else

		                                System.String name = transform3.name

		                                System.String string = System.String.Concat(name, " is represented multiple times in a single IK chain. Can't initiate solver.") //(String str0, String str1)
		                                message. = string

		                                INSN_1837B28B2:
		                                message. = "IKSolverLookAt head transform is null. Can't initiate solver."
		                            else
		                                message. = "IKSolverLookAt spine setup is invalid. Can't initiate solver."
		                            endif
                                    
		                            ulong local37 = 0
		                        endif
                                
		                        return local37
		                    endif
                            
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	RootMotion.FinalIK.IKSolver/Point[] GetPoints()
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes = this.eyes
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone head = this.head
		UnityEngine.Transform transform = head.transform
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local6) //(Object x, Object y)
		System.Int32 length = eyes.Length
		ulong local9 = 0
		System.Boolean local10 = boolean != False
		length += local10
		RootMotion.FinalIK.IKSolver/Point[] local11 = new RootMotion.FinalIK.IKSolver/Point[length]
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine2 = this.spine

		while (local9 < spine2.Length)
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine2[local9]

		    if (lookAtBone != 0)

		        if (spine2 == 0)
                    goto INSN_1837B257E
                endif
		    endif
            
		    local11[0] = lookAtBone
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine3 = this.spine
		    local9 += 1
		endwhile
        
		System.Int32 length2 = spine3.Length
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes2 = this.eyes
		System.Int32 length3 = spine3.Length
		System.Int32 length4 = eyes2.Length
		length3 += length4

		if (length2 >= length3)
            goto INSN_1837B24D1
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone2 = eyes2[local9]

		if (lookAtBone2 == 0)
            goto INSN_1837B249B
        endif

		if (local9 == 0)
            goto INSN_1837B25AE
        endif

		INSN_1837B249B:
		length2 += 4
		lookAtBone2. = lookAtBone2
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine4 = this.spine
		local9 += 1
		length2 += 1

		if (spine4 != 0)
            goto INSN_1837B2440
        endif

		INSN_1837B24D1:
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone head2 = this.head
		UnityEngine.Transform transform2 = head2.transform
		ulong local24 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(transform2, local24) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1837B255A
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone head3 = this.head

		if (head3 == 0)
            goto INSN_1837B2537
        endif

		if (boolean2 == False)
            goto INSN_1837B25DE
        endif

		INSN_1837B2537:
		System.Int32 length5 = local11.Length
		System.Int32 local28 = length5 - 1
		local28 += 4
		local28.m_value = head3

		INSN_1837B255A:
		return local11
		throw new System.NullReferenceException()

		INSN_1837B257E:

		INSN_1837B25AE:

		INSN_1837B25DE:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	RootMotion.FinalIK.IKSolver/Point GetPoint(UnityEngine.Transform transform)
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine
		ulong local3 = 0
		System.Int32 length = spine.Length

		if (local3 < length)
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine[local3]
		    UnityEngine.Transform transform = lookAtBone.transform

		    System.Boolean boolean = UnityEngine.Object.op_Equality(transform, transform) //(Object x, Object y)

		    if (boolean == False)
		        local3 += 1
		    endif
            
		    return lookAtBone
		endif
        
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes = this.eyes
		System.Int32 length2 = eyes.Length

		if (local3 >= length2)
            goto INSN_1837B2262
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone2 = eyes[local3]
		UnityEngine.Transform transform2 = lookAtBone2.transform

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform2, transform) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1837B225A
        endif
		local3 += 1

		INSN_1837B225A:

		INSN_1837B2262:
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone head = this.head
		UnityEngine.Transform transform3 = head.transform

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(transform3, transform) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_1837B22A6
        endif

		INSN_1837B22A6:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Boolean SetChain(UnityEngine.Transform[] spine, UnityEngine.Transform head, UnityEngine.Transform[] eyes, UnityEngine.Transform root)

		this.SetBones()
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = new RootMotion.FinalIK.IKSolverLookAt/LookAtBone()

		lookAtBone..ctor(head) //(Transform transform)
		this.head = lookAtBone

		this.SetBones()

		base.Initiate()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void OnInitiate()

		if ( == 0)
		    ulong local1 = 0

		    System.Boolean isPlaying = UnityEngine.Application.isPlaying

		    if (isPlaying != False)
                goto INSN_1837B2B4D
            endif
		endif
        
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine
		System.Int32 length = spine.Length

		if (length != 0)
            goto INSN_1837B2A95
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone head = this.head
		UnityEngine.Transform transform = head.transform
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local8) //(Object x, Object y)

		if (boolean != False)
            goto INSN_1837B2A82
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes = this.eyes
		System.Int32 length2 = eyes.Length

		if (length2 == 0)
            goto INSN_1837B2B4D
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone local12 = eyes[0]
		UnityEngine.Transform transform2 = local12.transform
		ulong local15 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(transform2, local15) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1837B2B4D
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes2 = this.eyes
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone local18 = eyes2[0]

		INSN_1837B2A82:
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone head2 = this.head
		UnityEngine.Transform transform3 = head2.transform

		INSN_1837B2A95:
		System.IntPtr m_CachedPtr = transform3.m_CachedPtr

		UnityEngine.Vector3 position = transform3.position
		UnityEngine.Transform root = this.root

		UnityEngine.Vector3 forward = transform3.forward
		System.Single single = forward.z
		this.IKPosition.z = single

		INSN_1837B2B4D:
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine2 = this.spine
		ulong local31 = 0
		System.Int32 length3 = spine2.Length

		if (local31 >= length3)
            goto INSN_1837B2B93
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine2[local31]
		UnityEngine.Transform root2 = this.root

		lookAtBone.Initiate(root2) //(Transform root)
		local31 += 1

		INSN_1837B2B93:
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone head3 = this.head

		if (head3 == 0)
            goto INSN_1837B2BA8
        endif
		UnityEngine.Transform root3 = this.root

		head3.Initiate(root3) //(Transform root)

		INSN_1837B2BA8:
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes3 = this.eyes
		System.Int32 length4 = eyes3.Length

		if (local31 >= length4)
            goto INSN_1837B2BE9
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone2 = eyes3[local31]
		UnityEngine.Transform root4 = this.root

		lookAtBone2.Initiate(root4) //(Transform root)
		local31 += 1

		INSN_1837B2BE9:
		UnityEngine.Vector3[] spineForwards = this.spineForwards

		if (spineForwards == 0)
            goto INSN_1837B2C0A
        endif
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine3 = this.spine
		System.Int32 length5 = spine3.Length

		if (spineForwards.Length == length5)
            goto INSN_1837B2C3C
        endif

		INSN_1837B2C0A:
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine4 = this.spine
		System.Int32 length6 = spine4.Length
		UnityEngine.Vector3[] local49 = new UnityEngine.Vector3[length6]
		this.spineForwards = local49

		INSN_1837B2C3C:

		if (this.headForwards != 0)
            goto INSN_1837B2C6D
        endif
		UnityEngine.Vector3[] local50 = new UnityEngine.Vector3[1]
		this.headForwards = local50

		INSN_1837B2C6D:

		if (this.eyeForward != 0)
            goto INSN_1837B2C9E
        endif
		UnityEngine.Vector3[] local51 = new UnityEngine.Vector3[1]
		this.eyeForward = local51

		INSN_1837B2C9E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void OnUpdate()
		System.Single iKPositionWeight = this.IKPositionWeight
		ulong local2 = 0

		if (local2 < iKPositionWeight)

		    System.Single single = UnityEngine.Mathf.Clamp(iKPositionWeight, local2, 1) //(Single value, Single min, Single max)
		    UnityEngine.Transform target = this.target
		    this.IKPositionWeight = single
		    ulong local7 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(target, local7) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Transform target2 = this.target

		        UnityEngine.Vector3 position = .position
		        System.Single single2 = position.z
		        this.IKPosition.z = single2
		    endif
            

		    this.SolveSpine()

		    this.SolveHead()

		    this.SolveEyes()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Boolean get_spineIsValid()
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine

		if (spine != 0)

		    if (spine.Length != 0)
		        ulong local2 = 0

		        while (local2 < spine.Length)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine[local2]

		            if (lookAtBone == 0)
                        goto INSN_1837B4623
                    endif
		            UnityEngine.Transform transform = lookAtBone.transform
		            ulong local6 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local6) //(Object x, Object y)

		            if (boolean != False)
                        goto INSN_1837B4623
                    endif
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine2 = this.spine
		            local2 += 1
		        endwhile
                
		        return True
		    endif
            
		    ulong local9 = 0
		    return local9
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Boolean get_spineIsEmpty()
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine
		System.Boolean local2 = spine.Length == 0
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SolveSpine()
		ulong local1 = 0
		ulong local2 = 0

		if (local2 < this.bodyWeight)
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine
		    System.Int32 length = spine.Length

		    if (length != 0)
		        System.Int32 local7 = length - 1
		          = local7.

		        UnityEngine.Vector3 position = spine.position

		        UnityEngine.Vector3 normalized = spine.normalized
		        RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine2 = this.spine
		        RootMotion.FinalIK.IKSolverLookAt/LookAtBone local15 = spine2[0]

		        UnityEngine.Vector3 forward = spine.forward
		        RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine3 = this.spine
		        ulong local20 = 0
		        System.Single clampWeight = this.clampWeight
		        System.Int32 length2 = spine3.Length

		        UnityEngine.Vector3[] forwards = this.GetForwards()
		        RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine4 = this.spine

		        while (local20 < spine4.Length)
		            UnityEngine.Vector3[] spineForwards = this.spineForwards
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine4[local20]
		            System.Int32 0 = 0
		            System.Single iKPositionWeight = this.IKPositionWeight
		            System.Single local29 = iKPositionWeight * this.bodyWeight

		            lookAtBone.LookAt(local20, local29) //(Vector3 direction, Single weight)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine5 = this.spine
		            local20 += 1
		        endwhile
                
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Boolean get_headIsValid()
		System.Boolean local1 = this.head != 0
		return local1



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Boolean get_headIsEmpty()
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone head = this.head
		UnityEngine.Transform transform = head.transform
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local4) //(Object x, Object y)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SolveHead()
		ulong local1 = 0
		ulong local2 = 0

		if (local2 < this.headWeight)

		    System.Boolean headIsEmpty = this.headIsEmpty

		    if (headIsEmpty == False)
		        RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine
		        System.Int32 length = spine.Length

		        if (length != 0)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine[length]
		            UnityEngine.Transform transform = lookAtBone.transform
		            ulong local10 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local10) //(Object x, Object y)

		            if (boolean != False)
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine2 = this.spine
		                System.Int32 length2 = spine2.Length
		                System.Int32 local14 = length2 - 1
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone2 = spine2[local14]
		            else
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone head = this.head
		            endif
                    

		            UnityEngine.Vector3 forward = this.forward
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone head2 = this.head
		            UnityEngine.Transform transform2 = head2.transform

		            UnityEngine.Vector3 position = this.position

		            UnityEngine.Vector3 normalized = this.normalized
		            System.Single iKPositionWeight = this.IKPositionWeight
		            System.Single local30 = iKPositionWeight * this.headWeight

		            System.Single single = UnityEngine.Mathf.Clamp01(local30) //(Single value)

		            UnityEngine.Vector3 normalized2 = this.normalized
		            System.Single clampWeightHead = this.clampWeightHead

		            UnityEngine.Vector3[] forwards = this.GetForwards()
		            UnityEngine.Vector3[] headForwards = this.headForwards
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone head3 = this.head
		            System.Single iKPositionWeight2 = this.IKPositionWeight
		            UnityEngine.Vector3 local44 = headForwards[1]
		            System.Single local45 = iKPositionWeight2 * this.headWeight

		            head3.LookAt()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Boolean get_eyesIsValid()
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes = this.eyes

		if (eyes != 0)

		    if (eyes.Length != 0)
		        ulong local2 = 0

		        while (local2 < eyes.Length)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = eyes[local2]

		            if (lookAtBone == 0)
                        goto INSN_1837B4493
                    endif
		            UnityEngine.Transform transform = lookAtBone.transform
		            ulong local6 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local6) //(Object x, Object y)

		            if (boolean != False)
                        goto INSN_1837B4493
                    endif
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes2 = this.eyes
		            local2 += 1
		        endwhile
                
		        return True
		    endif
            
		    ulong local9 = 0
		    return local9
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Boolean get_eyesIsEmpty()
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes = this.eyes
		System.Boolean local2 = eyes.Length == 0
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SolveEyes()
		ulong local1 = 0
		ulong local2 = 0

		if (local2 < this.eyesWeight)
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes = this.eyes

		    if (eyes.Length != 0)
		        ulong local4 = 0

		        while (local4 < eyes.Length)
		            RootMotion.FinalIK.IKSolverLookAt/LookAtBone head = this.head
		            UnityEngine.Transform transform = head.transform
		            ulong local8 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local8) //(Object x, Object y)

		            if (boolean != False)
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone head2 = this.head
		                UnityEngine.Transform transform2 = head2.transform
		            else
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine = this.spine
		                System.Int32 length = spine.Length

		                if (length != 0)
		                    local4 = length
		                    RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = spine[length]
		                    UnityEngine.Transform transform3 = lookAtBone.transform
		                else
		                    UnityEngine.Transform root = this.root
		                endif
                        

		                UnityEngine.Quaternion rotation = transform.rotation
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone head3 = this.head
		                UnityEngine.Transform transform4 = head3.transform
		                ulong local22 = 0

		                System.Boolean boolean2 = UnityEngine.Object.op_Inequality(transform4, local22) //(Object x, Object y)

		                if (boolean2 == False)
                            goto INSN_1837B35F5
                        endif
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone head4 = this.head

		                INSN_1837B35F5:
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] spine2 = this.spine
		                System.Int32 length2 = spine2.Length

		                if (length2 == 0)
                            goto INSN_1837B363C
                        endif
		                local4 = length2
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone2 = spine2[length2]

		                INSN_1837B363C:
		                UnityEngine.Transform root2 = this.root

		                UnityEngine.Vector3 forward = length2.forward
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes2 = this.eyes
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone3 = eyes2[local4]
		                System.Single single = lookAtBone3.baseForwardOffsetEuler.z

		                UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		                System.Single single2 = zero.z

		                System.Boolean boolean3 = UnityEngine.Vector3.op_Inequality()

		                if (boolean3 == False)
                            goto INSN_1837B3742
                        endif
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes3 = this.eyes
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone4 = eyes3[local4]

		                UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		                UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		                INSN_1837B3742:

		                UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		                System.Single single3 = this.IKPosition.z
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes4 = this.eyes
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone5 = eyes4[local4]
		                UnityEngine.Transform transform5 = lookAtBone5.transform

		                UnityEngine.Vector3 position = lookAtBone5.position
		                System.Single single4 = position.z

		                UnityEngine.Vector3 normalized = lookAtBone5.normalized
		                System.Single clampWeightEyes = this.clampWeightEyes

		                UnityEngine.Vector3[] forwards = this.GetForwards()
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes5 = this.eyes
		                UnityEngine.Vector3[] eyeForward = this.eyeForward
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone6 = eyes5[local4]
		                System.Single iKPositionWeight = this.IKPositionWeight
		                UnityEngine.Vector3 local70 = eyeForward[1]
		                System.Single local71 = iKPositionWeight * this.eyesWeight

		                lookAtBone6.LookAt()
		                RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] eyes6 = this.eyes
		                local4 += 1
		            endwhile
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	UnityEngine.Vector3[] GetForwards(UnityEngine.Vector3[]& forwards, UnityEngine.Vector3 baseForward, UnityEngine.Vector3 targetForward, System.Int32 bones, System.Single clamp)
		ulong local6 = 0

		if (local6 < )
		    System.Single single = targetForward.z
		    System.Single single2 = baseForward.z

		    System.Single single3 = UnityEngine.Vector3.Angle()
		    System.Single local11 = single3 / 180

		    if (constant2 > local6)
		        ulong local13 = 0

		        System.Single single4 = UnityEngine.Mathf.Clamp(1, local13, 1) //(Single value, Single min, Single max)
		    else
		    endif
            

		    if (constant2 <= local6)
                goto INSN_1837B1EAD
            endif
		    ulong local16 = 0

		    System.Single single5 = UnityEngine.Mathf.Clamp(1, local16, 1) //(Single value, Single min, Single max)

		    INSN_1837B1EAD:
		    System.Int32 clampSmoothing = this.clampSmoothing

		    if (clampSmoothing <= 0)
                goto INSN_1837B1EEB
            endif

		    if (clampSmoothing != 0)
                goto INSN_1837B1ED0
            endif

		    INSN_1837B1EEB:
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (clampSmoothing == 1)
                goto INSN_1837B1FDD
            endif
		    ulong local19 = 0
		    UnityEngine.AnimationCurve spineWeightCurve = this.spineWeightCurve

		    System.Single single6 = spineWeightCurve.Evaluate(local16) //(Single time)
		    System.Single single7 = targetForward.z
		    System.Single single8 = baseForward.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Slerp()
		    local19 += 1
		    System.Int32 0 = 0
		endwhile
        
		goto INSN_1837B204D
        
		System.Single single9 = targetForward.z
		ulong local28 = 0
		System.Single single10 = baseForward.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Slerp()

		INSN_1837B204D:
		return constant27
		endif
    
		ulong local32 = 0
		local32 += 1
		System.Int32 0 = 0

		if (constant35 == 0)
		endwhile
    
		goto INSN_1837B20DA
    

		INSN_1837B20DA:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void SetBones(UnityEngine.Transform[] array, RootMotion.FinalIK.IKSolverLookAt/LookAtBone[]& bones)

		if (array != 0)
		    System.Int32 length = array.Length
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] local4 = new RootMotion.FinalIK.IKSolverLookAt/LookAtBone[length]
		    bones. = local4
		    ulong local5 = 0
		    System.Int32 length2 = array.Length

		    if (local5 >= length2)
                goto INSN_1837B2F54
            endif
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (local5 != 0)
		        UnityEngine.Transform transform = array[local5]
		        local5 += 16
		        local5.m_value = transform
		        local5 += 1
		    endif
            
		    UnityEngine.Transform transform2 = array[local5]
		    RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = new RootMotion.FinalIK.IKSolverLookAt/LookAtBone()

		    lookAtBone..ctor(transform2) //(Transform transform)
		    throw new System.IndexOutOfRangeException()
		    local5 += 1
		endif
        
		ulong local12 = 0
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] local13 = new RootMotion.FinalIK.IKSolverLookAt/LookAtBone[local12]
		bones. = local13

		INSN_1837B2F54:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLookAt
	System.Void .ctor()
		ulong local1 = 0
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] local2 = new RootMotion.FinalIK.IKSolverLookAt/LookAtBone[local1]
		this.spine = local2
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone lookAtBone = new RootMotion.FinalIK.IKSolverLookAt/LookAtBone()

		lookAtBone..ctor()
		this.head = lookAtBone
		ulong local5 = 0
		RootMotion.FinalIK.IKSolverLookAt/LookAtBone[] local6 = new RootMotion.FinalIK.IKSolverLookAt/LookAtBone[local5]
		this.eyes = local6
		this.bodyWeight = 0.5
		this.headWeight = 0.5
		this.eyesWeight = 1
		this.clampWeight = 0.5
		this.clampWeightHead = 0.5
		this.clampWeightEyes = 0.5
		this.clampSmoothing = 2
		UnityEngine.Keyframe[] local7 = new UnityEngine.Keyframe[2]
		ulong local9 = 0
		ulong local10 = 0

		..ctor(local10, 0.30000001192092896) //(Single time, Single value)
		local7[0] = local9
		local7[3] = local9
		ulong local12 = 0

		..ctor(1, 1) //(Single time, Single value)
		local7[3] = local12
		local7[6] = local12
		UnityEngine.AnimationCurve animationCurve = new UnityEngine.AnimationCurve()

		animationCurve..ctor(local7) //(Keyframe[] keys)
		this.spineWeightCurve = animationCurve
		ulong local15 = 0
		UnityEngine.Vector3[] local16 = new UnityEngine.Vector3[local15]
		this.spineForwards = local16
		UnityEngine.Vector3[] local17 = new UnityEngine.Vector3[1]
		this.headForwards = local17
		UnityEngine.Vector3[] local18 = new UnityEngine.Vector3[1]
		this.eyeForward = local18

		base..ctor()
		return
		throw new System.NullReferenceException()


