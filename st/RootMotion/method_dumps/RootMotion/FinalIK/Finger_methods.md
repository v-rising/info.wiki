Type: Finger


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Boolean get_initiated()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Void set_initiated(System.Boolean value)
		this.<initiated>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	UnityEngine.Vector3 get_IKPosition()
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Void set_IKPosition(UnityEngine.Vector3 value)
		RootMotion.FinalIK.IKSolverLimb solver = this.solver
		System.Single single = value.z
		solver.IKPosition.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	UnityEngine.Quaternion get_IKRotation()
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Void set_IKRotation(UnityEngine.Quaternion value)
		RootMotion.FinalIK.IKSolverLimb solver = this.solver
		solver.IKRotation = constant2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Boolean IsValid(System.String& errorMessage)
		UnityEngine.Transform bone1 = this.bone1
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bone1, local4) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform bone2 = this.bone2
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(bone2, local8) //(Object x, Object y)

		    if (boolean2 == False)
		        UnityEngine.Transform transform = this.tip
		        ulong local12 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(transform, local12) //(Object x, Object y)

		        if (boolean3 == False)
		            return True
		        endif
                
		        errorMessage. = "One of the bones in the Finger Rig is null, can not initiate solvers."
		        ulong local14 = 0
		        return local14



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Void Initiate(UnityEngine.Transform hand, System.Int32 index)
		ulong local3 = 0
		this.<initiated>k__BackingField = local3
		System.String empty = System.String.Empty

		System.Boolean isValid = this.IsValid()

		if (isValid != False)
		    RootMotion.FinalIK.IKSolverLimb iKSolverLimb = new RootMotion.FinalIK.IKSolverLimb()

		    iKSolverLimb..ctor()
		    this.solver = iKSolverLimb
		    RootMotion.FinalIK.IKSolverLimb solver = this.solver
		    System.Single weight = this.weight
		    solver.IKPositionWeight = weight
		    RootMotion.FinalIK.IKSolverLimb solver2 = this.solver
		    solver2.bendModifier = 1
		    RootMotion.FinalIK.IKSolverLimb solver3 = this.solver
		    solver3.bendModifierWeight = 1
		    UnityEngine.Transform bone2 = this.bone2

		    UnityEngine.Vector3 position = solver.position
		    UnityEngine.Transform bone1 = this.bone1

		    UnityEngine.Vector3 position2 = solver.position
		    UnityEngine.Transform transform = this.tip

		    UnityEngine.Vector3 position3 = solver.position
		    UnityEngine.Transform bone12 = this.bone1

		    UnityEngine.Vector3 position4 = solver.position

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		    UnityEngine.Transform bone13 = this.bone1

		    UnityEngine.Quaternion rotation = solver.rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform transform2 = this.tip
		    System.Single single = vector32.z
		    this.bone1Axis.z = single

		    UnityEngine.Quaternion rotation2 = solver.rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform bone22 = this.bone2
		    System.Single single2 = vector33.z
		    this.tipAxis.z = single2

		    UnityEngine.Vector3 position5 = solver.position
		    UnityEngine.Transform bone14 = this.bone1

		    UnityEngine.Vector3 position6 = solver.position
		    UnityEngine.Transform transform3 = this.tip

		    UnityEngine.Vector3 position7 = solver.position
		    UnityEngine.Transform bone15 = this.bone1

		    UnityEngine.Vector3 position8 = solver.position
		    UnityEngine.Transform bone23 = this.bone2

		    UnityEngine.Vector3 position9 = solver.position
		    UnityEngine.Transform bone16 = this.bone1

		    UnityEngine.Vector3 position10 = solver.position

		    UnityEngine.Vector3 vector34 = UnityEngine.Vector3.Cross()

		    [instruction error - managed method being called is null]
		    UnityEngine.Transform bone17 = this.bone1

		    UnityEngine.Quaternion rotation3 = solver.rotation

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform transform4 = this.tip
		    System.Single single3 = vector35.z
		    this.bone1TwistAxis.z = single3

		    UnityEngine.Vector3 position11 = solver.position
		    RootMotion.FinalIK.IKSolverLimb solver4 = this.solver
		    System.Single single4 = position11.z
		    solver4.IKPosition.z = single4
		    UnityEngine.Transform transform5 = this.tip

		    UnityEngine.Quaternion rotation4 = solver4.rotation
		    RootMotion.FinalIK.IKSolverLimb solver5 = this.solver
		    solver5.IKRotation = constant39
		    UnityEngine.Transform bone3 = this.bone3
		    ulong local95 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(bone3, local95) //(Object x, Object y)

		    if (boolean != False)
		        RootMotion.FinalIK.IKSolverLimb solver6 = this.solver

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse()
		        UnityEngine.Transform bone32 = this.bone3

		        UnityEngine.Quaternion rotation5 = bone3.rotation

		        UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()
		        UnityEngine.Transform bone33 = this.bone3
		        this.bone3RelativeToTarget = constant50

		        UnityEngine.Vector3 localPosition = bone3.localPosition
		        UnityEngine.Transform bone34 = this.bone3
		        System.Single single5 = localPosition.z
		        this.bone3DefaultLocalPosition.z = single5

		        UnityEngine.Quaternion localRotation = bone3.localRotation
		        this.bone3DefaultLocalRotation = constant53
		    endif
            
		    RootMotion.FinalIK.IKSolverLimb solver7 = this.solver
		    UnityEngine.Transform transform6 = this.tip
		    UnityEngine.Transform bone24 = this.bone2
		    UnityEngine.Transform bone18 = this.bone1

		    System.Boolean boolean2 = solver7.SetChain(bone18, bone24, transform6, hand) //(Transform bone1, Transform bone2, Transform bone3, Transform root)
		    RootMotion.FinalIK.IKSolverLimb solver8 = this.solver

		    solver8.Initiate(hand) //(Transform root)
		    this.<initiated>k__BackingField = True
		    return
		endif
        

		RootMotion.Warning.Log()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Void FixTransforms()

		if (this.<initiated>k__BackingField != False)
		    ulong local1 = 0

		    if (local1 < this.weight)
		        RootMotion.FinalIK.IKSolverLimb solver = this.solver

		        solver.FixTransforms()
		        UnityEngine.Transform bone3 = this.bone3
		        ulong local5 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(bone3, local5) //(Object x, Object y)

		        if (boolean != False)
		            UnityEngine.Transform bone32 = this.bone3
		            System.Single single = this.bone3DefaultLocalPosition.z

		            bone32.set_localPosition()
		            UnityEngine.Transform bone33 = this.bone3
		            UnityEngine.Quaternion bone3DefaultLocalRotation = this.bone3DefaultLocalRotation

		            bone33.localRotation = bone3DefaultLocalRotation
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Void StoreDefaultLocalState()

		if (constant1 == 0)
		endif
        

		if (this.<initiated>k__BackingField == False)
            goto INSN_1839AB51B
        endif
		RootMotion.FinalIK.IKSolverLimb solver = this.solver

		solver.StoreDefaultLocalState()
		UnityEngine.Transform bone3 = this.bone3
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(bone3, local4) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1839AB51B
        endif
		UnityEngine.Transform bone32 = this.bone3

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.Transform bone33 = this.bone3
		System.Single single = localPosition.z
		this.bone3DefaultLocalPosition.z = single

		UnityEngine.Quaternion localRotation = .localRotation
		this.bone3DefaultLocalRotation = constant19

		INSN_1839AB51B:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Void Update(System.Single masterWeight)

		if (this.<initiated>k__BackingField != False)
		    System.Single local2 = masterWeight * this.weight
		    ulong local3 = 0

		    if (local3 < local2)
		        RootMotion.FinalIK.IKSolverLimb solver = this.solver
		        UnityEngine.Transform target = this.target
		        solver.target = target
		        UnityEngine.Transform target2 = this.target
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(target2, local8) //(Object x, Object y)

		        if (boolean != False)
		            UnityEngine.Transform target3 = this.target

		            UnityEngine.Vector3 position = target2.position
		            RootMotion.FinalIK.IKSolverLimb solver2 = this.solver
		            System.Single single = position.z
		            solver2.IKPosition.z = single
		            UnityEngine.Transform target4 = this.target

		            UnityEngine.Quaternion rotation = solver2.rotation
		            RootMotion.FinalIK.IKSolverLimb solver3 = this.solver
		            solver3.IKRotation = constant18
		        endif
                

		        if (this.rotationDOF != 0)
                    goto INSN_1839AB74F
                endif
		        RootMotion.FinalIK.IKSolverLimb solver4 = this.solver

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        UnityEngine.Transform bone1 = this.bone1

		        UnityEngine.Quaternion rotation2 = solver4.rotation
		        System.Single single2 = this.bone1Axis.z

		        UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		        RootMotion.FinalIK.IKSolverLimb solver5 = this.solver

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		        RootMotion.FinalIK.IKSolverLimb solver6 = this.solver
		        solver6.IKRotation = constant26

		        INSN_1839AB74F:
		        UnityEngine.Transform bone3 = this.bone3
		        ulong local41 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(bone3, local41) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_1839AB868
                endif
		        UnityEngine.Transform bone32 = this.bone3
		        System.Single local44 = local2 * this.rotationWeight

		        if (local44 >= 1)
                    goto INSN_1839AB818
                endif

		        UnityEngine.Quaternion rotation3 = bone3.rotation
		        RootMotion.FinalIK.IKSolverLimb solver7 = this.solver

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Lerp()

		        INSN_1839AB818:
		        RootMotion.FinalIK.IKSolverLimb solver8 = this.solver

		        UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()

		        bone32.set_rotation()

		        INSN_1839AB868:
		        UnityEngine.Transform transform = this.tip
		        RootMotion.FinalIK.IKSolverLimb solver9 = this.solver

		        UnityEngine.Vector3 position2 = bone32.position
		        UnityEngine.Transform bone12 = this.bone1

		        UnityEngine.Vector3 position3 = bone32.position
		        UnityEngine.Transform bone2 = this.bone2

		        UnityEngine.Vector3 position4 = bone32.position
		        UnityEngine.Transform bone13 = this.bone1

		        UnityEngine.Vector3 position5 = bone32.position

		        UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Cross()
		        System.Single single3 = vector33.z
		        solver9.bendNormal.z = single3
		        RootMotion.FinalIK.IKSolverLimb solver10 = this.solver
		        solver10.IKPositionWeight = local2
		        RootMotion.FinalIK.IKSolverLimb solver11 = this.solver
		        System.Single rotationWeight = this.rotationWeight
		        solver11.IKRotationWeight = rotationWeight
		        RootMotion.FinalIK.IKSolverLimb solver12 = this.solver
		        System.Single rotationWeight2 = this.rotationWeight
		        solver12.bendModifierWeight = rotationWeight2
		        RootMotion.FinalIK.IKSolverLimb solver13 = this.solver

		        solver13.Update()

		        if (this.fixBone1Twist == False)
                    goto INSN_1839ABCE3
                endif
		        UnityEngine.Transform bone22 = this.bone2

		        UnityEngine.Quaternion rotation4 = solver13.rotation
		        UnityEngine.Transform bone14 = this.bone1

		        UnityEngine.Quaternion rotation5 = solver13.rotation
		        System.Single single4 = this.bone1TwistAxis.z

		        UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		        UnityEngine.Transform bone23 = this.bone2

		        UnityEngine.Vector3 position6 = single4.position
		        UnityEngine.Transform bone15 = this.bone1

		        UnityEngine.Vector3 position7 = single4.position

		        UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.LookRotation()

		        UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.Inverse()
		        RootMotion.FinalIK.IKSolverLimb solver14 = this.solver
		        System.Single single5 = solver14.bendNormal.z

		        UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		        UnityEngine.Transform bone24 = this.bone2
		        UnityEngine.Transform bone16 = this.bone1

		        UnityEngine.Vector3 position8 = single5.position
		        UnityEngine.Transform bone17 = this.bone1

		        UnityEngine.Vector3 position9 = single5.position
		        System.Single local124 =  * 57.29578

		        UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.AngleAxis()
		        UnityEngine.Transform bone18 = this.bone1

		        UnityEngine.Quaternion rotation6 = single5.rotation

		        UnityEngine.Quaternion quaternion9 = UnityEngine.Quaternion.op_Multiply()

		        bone16.set_rotation()
		        UnityEngine.Transform bone25 = this.bone2

		        bone25.set_rotation()

		        INSN_1839ABCE3:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Finger
	System.Void .ctor()
		this.weight = 1
		this.rotationWeight = 1

		base..ctor()
		return


