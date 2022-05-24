Type: IKSolverTrigonometric


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void SetBendGoalPosition(UnityEngine.Vector3 goalPosition, System.Single weight)

		if ( != 0)
		    ulong local3 = 0

		    if (local3 < weight)
		        RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		        UnityEngine.Transform transform = bone1.transform

		        UnityEngine.Vector3 position = this.position
		        RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone12 = this.bone1
		        UnityEngine.Transform transform2 = bone12.transform

		        UnityEngine.Vector3 position2 = this.position

		        UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		        System.Single single = vector3.z

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		        System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		        if (boolean != False)

		            if (weight < 1)
		                System.Single single2 = this.bendNormal.z

		                System.Single single3 = UnityEngine.Mathf.Clamp01(weight) //(Single value)
		                this.bendNormal.z = single2
		            endif
                    
		        endif
                
		        return
		    endif
            
		    this.bendNormal.z = single
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void SetBendPlaneToCurrent()

		if ( != 0)
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2
		    UnityEngine.Transform transform = bone2.transform

		    UnityEngine.Vector3 position = this.position
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		    UnityEngine.Transform transform2 = bone1.transform

		    UnityEngine.Vector3 position2 = this.position
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		    UnityEngine.Transform transform3 = bone3.transform

		    UnityEngine.Vector3 position3 = this.position
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone22 = this.bone2
		    UnityEngine.Transform transform4 = bone22.transform

		    UnityEngine.Vector3 position4 = this.position

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		    System.Single single = vector3.z

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		    if (boolean != False)
		        this.bendNormal.z = single
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void SetIKRotation(UnityEngine.Quaternion rotation)
		this.IKRotation = constant1
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void SetIKRotationWeight(System.Single weight)
		ulong local2 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local2, 1) //(Single value, Single min, Single max)
		this.IKRotationWeight = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	UnityEngine.Quaternion GetIKRotation()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Single GetIKRotationWeight()
		System.Single iKRotationWeight = this.IKRotationWeight
		return iKRotationWeight



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	RootMotion.FinalIK.IKSolver/Point[] GetPoints()
		RootMotion.FinalIK.IKSolver/Point[] local1 = new RootMotion.FinalIK.IKSolver/Point[3]
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1

		if (bone1 != 0)

		    if (local1 == 0)
                goto INSN_184F70193
            endif
		endif
        
		local1[0] = bone1
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2

		if (bone2 == 0)
            goto INSN_184F7012C
        endif

		if (local1 == 0)
            goto INSN_184F701B3
        endif

		INSN_184F7012C:
		local1[1] = bone2
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3

		if (bone3 == 0)
            goto INSN_184F70165
        endif

		if (local1 == 0)
            goto INSN_184F701D3
        endif

		INSN_184F70165:
		local1[2] = bone3
		return local1
		throw new System.NullReferenceException()

		INSN_184F70193:

		INSN_184F701B3:

		INSN_184F701D3:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	RootMotion.FinalIK.IKSolver/Point GetPoint(UnityEngine.Transform transform)
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		UnityEngine.Transform transform = bone1.transform

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, transform) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2
		    UnityEngine.Transform transform2 = bone2.transform

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform2, transform) //(Object x, Object y)

		    if (boolean2 == False)
		        RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		        UnityEngine.Transform transform3 = bone3.transform

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(transform3, transform) //(Object x, Object y)

		        if (boolean3 == False)
		            ulong local14 = 0
		            return local14
		        endif
                
		        RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone32 = this.bone3
		        return bone32
		    endif
            
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone22 = this.bone2
		    return bone22
		endif
        
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone12 = this.bone1
		return bone12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1

		bone1.StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2

		bone2.StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3

		bone3.StoreDefaultLocalState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void FixTransforms()

		if ( != 0)
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1

		    bone1.FixTransform()
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2

		    bone2.FixTransform()
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3

		    bone3.FixTransform()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Boolean IsValid(System.String& message)
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		UnityEngine.Transform transform = bone1.transform
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local5) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2
		    UnityEngine.Transform transform2 = bone2.transform
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform2, local10) //(Object x, Object y)

		    if (boolean2 == False)
		        RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		        UnityEngine.Transform transform3 = bone3.transform
		        ulong local15 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(transform3, local15) //(Object x, Object y)

		        if (boolean3 == False)
		            UnityEngine.Transform[] local17 = new UnityEngine.Transform[3]
		            RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone12 = this.bone1
		            UnityEngine.Transform transform4 = bone12.transform

		            if (transform4 != 0)

		                if (local17 == 0)
                            goto INSN_184F70A7A
                        endif
		            endif
                    
		            local17[0] = transform4
		            RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone22 = this.bone2
		            UnityEngine.Transform transform5 = bone22.transform

		            if (transform5 == 0)
                        goto INSN_184F7080B
                    endif

		            if (local17 == 0)
                        goto INSN_184F70A9A
                    endif

		            INSN_184F7080B:
		            local17[1] = transform5
		            RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone32 = this.bone3
		            UnityEngine.Transform transform6 = bone32.transform

		            if (transform6 == 0)
                        goto INSN_184F70855
                    endif

		            if (local17 == 0)
                        goto INSN_184F70ABA
                    endif

		            INSN_184F70855:
		            local17[2] = transform6

		            UnityEngine.Object object = RootMotion.Hierarchy.ContainsDuplicate(local17) //(Object[] objects)
		            ulong local27 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality(object, local27) //(Object x, Object y)

		            if (boolean4 != False)
                        goto INSN_184F70A38
                    endif
		            RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone13 = this.bone1
		            UnityEngine.Transform transform7 = bone13.transform

		            UnityEngine.Vector3 position = .position
		            RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone23 = this.bone2
		            System.Single single = position.z
		            UnityEngine.Transform transform8 = bone23.transform

		            UnityEngine.Vector3 position2 = .position
		            System.Single single2 = position2.z

		            System.Boolean boolean5 = UnityEngine.Vector3.op_Equality()

		            if (boolean5 != False)
                        goto INSN_184F70A25
                    endif
		            RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone24 = this.bone2
		            UnityEngine.Transform transform9 = bone24.transform

		            UnityEngine.Vector3 position3 = .position
		            RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone33 = this.bone3
		            System.Single single3 = position3.z
		            UnityEngine.Transform transform10 = bone33.transform

		            UnityEngine.Vector3 position4 = .position
		            System.Single single4 = position4.z

		            System.Boolean boolean6 = UnityEngine.Vector3.op_Equality()

		            if (boolean6 != False)
                        goto INSN_184F709F5
                    endif

		            INSN_184F709F5:
		            message. = "second bone position is the same as third bone position."
		            ulong local53 = 0
		            return local53

		            INSN_184F70A25:

		            INSN_184F70A38:

		            System.String name = .name

		            System.String string = System.String.Concat(name, " is represented multiple times in the Bones.") //(String str0, String str1)
		        endif
                
		        message. = "Please assign all Bones to the IK solver."
		        throw new System.NullReferenceException()

		        INSN_184F70A7A:

		        INSN_184F70A9A:

		        INSN_184F70ABA:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Boolean SetChain(UnityEngine.Transform bone1, UnityEngine.Transform bone2, UnityEngine.Transform bone3, UnityEngine.Transform root)
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		bone1.transform = bone1
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2
		bone2.transform = bone2
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		bone3.transform = bone3

		base.Initiate()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	static System.Void Solve(UnityEngine.Transform bone1, UnityEngine.Transform bone2, UnityEngine.Transform bone3, UnityEngine.Vector3 targetPosition, UnityEngine.Vector3 bendNormal, System.Single weight)
		ulong local6 = 0
		ulong local7 = 0

		if (local7 < )

		    UnityEngine.Vector3 position = .position
		    System.Single single = targetPosition.z
		    System.Single single2 = position.z

		    System.Single single3 = UnityEngine.Mathf.Clamp01(single) //(Single value)

		    UnityEngine.Vector3 position2 = .position
		    System.Single single4 = position2.z
		    single3 = single

		    System.Single magnitude = .magnitude

		    if (bone1 != 0)

		        UnityEngine.Vector3 position3 = .position
		        System.Single single5 = position3.z

		        UnityEngine.Vector3 position4 = .position
		        System.Single single6 = position4.z

		        System.Single sqrMagnitude = .sqrMagnitude

		        UnityEngine.Vector3 position5 = .position
		        System.Single single7 = position5.z

		        UnityEngine.Vector3 position6 = .position
		        System.Single single8 = position6.z

		        System.Single sqrMagnitude2 = .sqrMagnitude
		          = single7.

		        UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		        System.Single single9 = vector3.z
		        sqrMagnitude2 = magnitude
		        ulong local39 = 0
		        System.Single local40 = sqrMagnitude * 0.5
		        sqrMagnitude2 = local40
		        sqrMagnitude2 = sqrMagnitude

		        System.Single single10 = UnityEngine.Mathf.Clamp(sqrMagnitude2, local39, Infinity) //(Single value, Single min, Single max)
		        magnitude = single10

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        System.Single single11 = zero.z

		        System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		        if (boolean == False)

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		            UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		        else

		            UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		        endif
                
		        System.Single single12 = zero2.z

		        UnityEngine.Vector3 position7 = .position
		        System.Single single13 = position7.z

		        UnityEngine.Vector3 position8 = .position
		        System.Single single14 = position8.z
		        single13 = local40

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.FromToRotation()
		        ulong local66 = 0

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()

		        UnityEngine.Quaternion rotation = .rotation

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()

		        bone1.set_rotation()

		        UnityEngine.Vector3 position9 = .position
		        System.Single single15 = position9.z

		        UnityEngine.Vector3 position10 = .position
		        System.Single single16 = position10.z

		        UnityEngine.Vector3 position11 = .position
		        System.Single single17 = position11.z

		        UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity

		        UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.Lerp()

		        UnityEngine.Quaternion rotation2 = .rotation

		        UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()

		        bone2.set_rotation()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	static UnityEngine.Vector3 GetDirectionToBendPoint(UnityEngine.Vector3 direction, System.Single directionMag, UnityEngine.Vector3 bendDirection, System.Single sqrMag1, System.Single sqrMag2)
		System.Single local6 =  * 0.5

		System.Single single = UnityEngine.Mathf.Clamp()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		else

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		endif
        
		System.Single single3 = zero2.z
		direction.z = single3
		return direction



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void OnInitiate()
		System.Single single = this.bendNormal.z

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean != False)

		    UnityEngine.Vector3 right = UnityEngine.Vector3.right
		    System.Single single3 = right.z
		    this.bendNormal.z = single3
		endif
        

		this.OnInitiateVirtual()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		UnityEngine.Transform transform = bone3.transform

		UnityEngine.Vector3 position = .position
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone32 = this.bone3
		System.Single single4 = position.z
		this.IKPosition.z = single4
		UnityEngine.Transform transform2 = bone32.transform

		UnityEngine.Quaternion rotation = .rotation
		this.IKRotation = constant14

		this.InitiateBones()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone33 = this.bone3
		UnityEngine.Transform transform3 = bone33.transform

		UnityEngine.Transform parent = transform3.parent
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2
		UnityEngine.Transform transform4 = bone2.transform

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent, transform4) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_184F70CCE
        endif
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone22 = this.bone2
		UnityEngine.Transform transform5 = bone22.transform

		UnityEngine.Transform parent2 = transform5.parent
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		UnityEngine.Transform transform6 = bone1.transform

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(parent2, transform6) //(Object x, Object y)
		System.Boolean local36 = boolean3 == False

		INSN_184F70CCE:
		ulong local37 = 0
		this.directHierarchy = local37
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Boolean IsDirectHierarchy()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		UnityEngine.Transform transform = bone3.transform

		UnityEngine.Transform parent = transform.parent
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2
		UnityEngine.Transform transform2 = bone2.transform

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, transform2) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone22 = this.bone2
		    UnityEngine.Transform transform3 = bone22.transform

		    UnityEngine.Transform parent2 = transform3.parent
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		    UnityEngine.Transform transform4 = bone1.transform

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent2, transform4) //(Object x, Object y)

		    if (boolean2 == False)
		        return True
		    endif
            
		    ulong local17 = 0
		    return local17
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void InitiateBones()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		UnityEngine.Transform transform = bone2.transform

		UnityEngine.Vector3 position = this.position

		bone1.Initiate()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone22 = this.bone2
		UnityEngine.Transform transform2 = bone3.transform

		UnityEngine.Vector3 position2 = bone1.position
		System.Single single = position2.z

		bone22.Initiate()

		if ( != 0)
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone23 = this.bone2
		    UnityEngine.Transform transform3 = bone23.transform

		    UnityEngine.Vector3 position3 = bone22.position
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone12 = this.bone1
		    UnityEngine.Transform transform4 = bone12.transform

		    UnityEngine.Vector3 position4 = bone22.position
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone32 = this.bone3
		    UnityEngine.Transform transform5 = bone32.transform

		    UnityEngine.Vector3 position5 = bone22.position
		    RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone24 = this.bone2
		    UnityEngine.Transform transform6 = bone24.transform

		    UnityEngine.Vector3 position6 = bone22.position

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		    System.Single single2 = vector3.z

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		    if (boolean != False)
		        this.bendNormal.z = single2
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void OnUpdate()
		System.Single iKPositionWeight = this.IKPositionWeight
		ulong local4 = 0
		ulong local5 = 0

		System.Single single = UnityEngine.Mathf.Clamp(iKPositionWeight, local4, 1) //(Single value, Single min, Single max)
		this.IKPositionWeight = single
		System.Single iKRotationWeight = this.IKRotationWeight
		ulong local9 = 0

		System.Single single2 = UnityEngine.Mathf.Clamp(iKRotationWeight, local9, 1) //(Single value, Single min, Single max)
		UnityEngine.Transform target = this.target
		this.IKRotationWeight = single2
		ulong local13 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(target, local13) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform target2 = this.target

		    UnityEngine.Vector3 position = target.position
		    UnityEngine.Transform target3 = this.target
		    System.Single single3 = position.z
		    this.IKPosition.z = single3

		    UnityEngine.Quaternion rotation = target.rotation
		    this.IKRotation = constant15
		endif
        

		this.OnUpdateVirtual()
		System.Single iKPositionWeight2 = this.IKPositionWeight
		ulong local23 = 0

		if (iKPositionWeight2 <= local5)
            goto INSN_184F715E5
        endif

		if (this.directHierarchy != local23)
            goto INSN_184F70F2F
        endif
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone2 = this.bone2
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone1 = this.bone1
		UnityEngine.Transform transform = bone2.transform

		UnityEngine.Vector3 position2 = this.position

		bone1.Initiate()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone3 = this.bone3
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone22 = this.bone2
		UnityEngine.Transform transform2 = bone3.transform

		UnityEngine.Vector3 position3 = bone1.position

		bone22.Initiate()

		INSN_184F70F2F:
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone23 = this.bone2
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone12 = this.bone1
		UnityEngine.Transform transform3 = bone23.transform

		UnityEngine.Vector3 position4 = bone22.position
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone13 = this.bone1
		UnityEngine.Transform transform4 = bone13.transform

		UnityEngine.Vector3 position5 = bone22.position

		System.Single sqrMagnitude = bone22.sqrMagnitude
		bone12.sqrMag = sqrMagnitude
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone32 = this.bone3
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone24 = this.bone2
		UnityEngine.Transform transform5 = bone32.transform

		UnityEngine.Vector3 position6 = bone22.position
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone25 = this.bone2
		UnityEngine.Transform transform6 = bone25.transform

		UnityEngine.Vector3 position7 = bone22.position

		System.Single sqrMagnitude2 = bone22.sqrMagnitude
		bone24.sqrMag = sqrMagnitude2

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		if (boolean2 == False)
            goto INSN_184F71124
        endif

		base.LogWarning("IKSolverTrigonometric Bend Normal is Vector3.zero.") //(String message)

		INSN_184F71124:
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone33 = this.bone3
		UnityEngine.Transform transform7 = bone33.transform

		UnityEngine.Vector3 position8 = this.position
		System.Single single4 = this.IKPosition.z
		System.Single iKPositionWeight3 = this.IKPositionWeight
		System.Single single5 = position8.z

		System.Single single6 = UnityEngine.Mathf.Clamp01(iKPositionWeight3) //(Single value)
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone14 = this.bone1
		this.weightIKPosition.z = single5

		UnityEngine.Vector3 bendNormalFromCurrentRotation = single4.GetBendNormalFromCurrentRotation()
		System.Single single7 = this.bendNormal.z
		System.Single iKPositionWeight4 = this.IKPositionWeight

		System.Single single8 = UnityEngine.Mathf.Clamp01(iKPositionWeight4) //(Single value)
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone26 = this.bone2
		UnityEngine.Transform transform8 = bone26.transform

		UnityEngine.Vector3 position9 = single7.position
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone15 = this.bone1
		UnityEngine.Transform transform9 = bone15.transform

		UnityEngine.Vector3 position10 = single7.position

		UnityEngine.Vector3 bendDirection = single7.GetBendDirection()
		System.Single iKPositionWeight5 = this.IKPositionWeight

		System.Single single9 = UnityEngine.Mathf.Clamp01(iKPositionWeight5) //(Single value)

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero

		System.Boolean boolean3 = UnityEngine.Vector3.op_Equality()

		if (boolean3 == False)
            goto INSN_184F71494
        endif
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone27 = this.bone2
		UnityEngine.Transform transform10 = bone27.transform

		UnityEngine.Vector3 position11 = single7.position
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone16 = this.bone1
		UnityEngine.Transform transform11 = bone16.transform

		UnityEngine.Vector3 position12 = single7.position

		INSN_184F71494:
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone17 = this.bone1
		UnityEngine.Transform transform12 = bone17.transform

		UnityEngine.Quaternion rotation2 = single7.GetRotation()

		transform12.set_rotation()
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone28 = this.bone2
		UnityEngine.Transform transform13 = bone28.transform

		UnityEngine.Vector3 position13 = transform12.position
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone29 = this.bone2

		UnityEngine.Vector3 bendNormalFromCurrentRotation2 = transform12.GetBendNormalFromCurrentRotation()

		UnityEngine.Quaternion rotation3 = transform12.GetRotation()

		transform13.set_rotation()

		INSN_184F715E5:
		System.Single iKRotationWeight2 = this.IKRotationWeight

		if (iKRotationWeight2 <= local5)
            goto INSN_184F7165C
        endif
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone bone34 = this.bone3
		UnityEngine.Transform transform14 = bone34.transform

		UnityEngine.Quaternion rotation4 = transform13.rotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Slerp()

		transform14.set_rotation()

		INSN_184F7165C:

		this.OnPostSolveVirtual()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void OnInitiateVirtual()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void OnUpdateVirtual()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void OnPostSolveVirtual()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	UnityEngine.Vector3 GetBendDirection(UnityEngine.Vector3 IKPosition, UnityEngine.Vector3 bendNormal)
		ulong local3 = 0
		  = IKPosition.
		  = local3.

		UnityEngine.Vector3 position = .position

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    System.Single sqrMagnitude = .sqrMagnitude
		    ulong local15 = 0
		      = IKPosition.
		      = IKPosition.
		      = boolean.
		    System.Single local17 = local15 * 0.5
		    ulong local19 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(local15, local19, Infinity) //(Single value, Single min, Single max)
		    sqrMagnitude = single

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		else

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		endif
        
		System.Single single2 = zero2.z
		this. = single2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverTrigonometric
	System.Void .ctor()
		this.IKRotationWeight = 1

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.IKRotation = constant6

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single = right.z
		this.bendNormal.z = single
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone trigonometricBone = new RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone()

		trigonometricBone..ctor()
		this.bone1 = trigonometricBone
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone trigonometricBone2 = new RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone()

		trigonometricBone2..ctor()
		this.bone2 = trigonometricBone2
		RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone trigonometricBone3 = new RootMotion.FinalIK.IKSolverTrigonometric/TrigonometricBone()

		trigonometricBone3..ctor()
		this.bone3 = trigonometricBone3
		this.directHierarchy = True

		base..ctor()
		return


