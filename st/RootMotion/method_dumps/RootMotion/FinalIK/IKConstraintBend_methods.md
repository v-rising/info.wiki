Type: IKConstraintBend


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	System.Boolean IsValid(RootMotion.FinalIK.IKSolverFullBody solver, RootMotion.Warning/Logger logger)
		UnityEngine.Transform bone1 = this.bone1
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bone1, local5) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform bone2 = this.bone2
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(bone2, local9) //(Object x, Object y)

		    if (boolean2 == False)
		        UnityEngine.Transform bone3 = this.bone3
		        ulong local13 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(bone3, local13) //(Object x, Object y)

		        if (boolean3 == False)
		            UnityEngine.Transform bone12 = this.bone1

		            RootMotion.FinalIK.IKSolver/Point point = solver.GetPoint(bone12) //(Transform transform)

		            if (point != 0)
		                UnityEngine.Transform bone22 = this.bone2

		                RootMotion.FinalIK.IKSolver/Point point2 = solver.GetPoint(bone22) //(Transform transform)

		                if (point2 != 0)
		                    UnityEngine.Transform bone32 = this.bone3

		                    RootMotion.FinalIK.IKSolver/Point point3 = solver.GetPoint(bone32) //(Transform transform)

		                    if (point3 != 0)
		                    else

		                        if (logger != 0)
		                            UnityEngine.Transform bone33 = this.bone3

		                            System.String name = bone33.name

		                            System.String string = System.String.Concat("Bend Constraint is referencing to a bone '", name, "' that does not excist in the Node Chain.") //(String str0, String str1, String str2)
		                        else

		                            if (logger != 0)
		                                UnityEngine.Transform bone23 = this.bone2

		                                System.String name2 = bone23.name

		                                System.String string2 = System.String.Concat("Bend Constraint is referencing to a bone '", name2, "' that does not excist in the Node Chain.") //(String str0, String str1, String str2)
		                            else

		                                if (logger != 0)
		                                    UnityEngine.Transform bone13 = this.bone1

		                                    System.String name3 = bone13.name

		                                    System.String string3 = System.String.Concat("Bend Constraint is referencing to a bone '", name3, "' that does not excist in the Node Chain.") //(String str0, String str1, String str2)
		                                else

		                                    if (logger != 0)
		                                    endif
                                            

		                                    logger.Invoke("Bend Constraint contains a null reference.") //(String message)
		                                endif
                                        
		                                ulong local37 = 0
		                            endif
                                    
		                            return local37
		                            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	System.Boolean get_initiated()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	System.Void set_initiated(System.Boolean value)
		this.<initiated>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	System.Void .ctor()

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single = right.z
		this.direction.z = single
		this.clampF = 0.505

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	System.Void .ctor(UnityEngine.Transform bone1, UnityEngine.Transform bone2, UnityEngine.Transform bone3)

		UnityEngine.Vector3 right = UnityEngine.Vector3.right
		System.Single single = right.z
		this.direction.z = single
		this.clampF = 0.505

		base..ctor()
		this.bone1 = bone1
		this.bone2 = bone2
		this.bone3 = bone3



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	System.Void SetBones(UnityEngine.Transform bone1, UnityEngine.Transform bone2, UnityEngine.Transform bone3)
		this.bone1 = bone1
		this.bone2 = bone2
		this.bone3 = bone3



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	System.Void Initiate(RootMotion.FinalIK.IKSolverFullBody solver)
		ulong local4 = 0

		solver.GetChainAndNodeIndexes()

		solver.GetChainAndNodeIndexes()

		solver.GetChainAndNodeIndexes()
		UnityEngine.Transform bone2 = this.bone2

		UnityEngine.Vector3 position = solver.position
		UnityEngine.Transform bone1 = this.bone1

		UnityEngine.Vector3 position2 = solver.position
		System.Int32 nodeIndex3 = this.nodeIndex3
		System.Int32 chainIndex3 = this.chainIndex3

		RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(chainIndex3, nodeIndex3) //(Int32 chainIndex, Int32 nodeIndex)
		System.Int32 nodeIndex1 = this.nodeIndex1
		System.Int32 chainIndex1 = this.chainIndex1

		RootMotion.FinalIK.IKSolver/Node node2 = solver.GetNode(chainIndex1, nodeIndex1) //(Int32 chainIndex, Int32 nodeIndex)

		[instruction error - managed method being called is null]
		System.Int32 nodeIndex2 = this.nodeIndex2
		System.Int32 chainIndex2 = this.chainIndex2

		RootMotion.FinalIK.IKSolver/Node node3 = solver.GetNode(chainIndex2, nodeIndex2) //(Int32 chainIndex, Int32 nodeIndex)
		System.Int32 nodeIndex12 = this.nodeIndex1
		System.Int32 chainIndex12 = this.chainIndex1

		RootMotion.FinalIK.IKSolver/Node node4 = solver.GetNode(chainIndex12, nodeIndex12) //(Int32 chainIndex, Int32 nodeIndex)
		System.Single single = node4.solverPosition.z

		[instruction error - managed method being called is null]
		this.direction.z = single

		if (this.limbOrientationsSet == local4)
		    UnityEngine.Transform bone12 = this.bone1

		    UnityEngine.Quaternion rotation = solver.rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		    System.Single single2 = this.direction.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform bone3 = this.bone3
		    System.Single single3 = vector3.z
		    this.defaultLocalDirection.z = single3

		    UnityEngine.Vector3 position3 = single2.position
		    UnityEngine.Transform bone13 = this.bone1

		    UnityEngine.Vector3 position4 = single2.position

		    UnityEngine.Vector3 normalized = single2.normalized
		    System.Single single4 = this.direction.z

		    UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Cross()
		    UnityEngine.Transform bone32 = this.bone3

		    UnityEngine.Quaternion rotation2 = single4.rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single5 = vector33.z
		    this.defaultChildDirection.z = single5
		endif
        
		this.<initiated>k__BackingField = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	System.Void SetLimbOrientation(UnityEngine.Vector3 upper, UnityEngine.Vector3 lower, UnityEngine.Vector3 last)
		System.Single single = upper.z

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean != False)

		    UnityEngine.Debug.LogError("Attempting to set limb orientation to Vector3.zero axis") //(Object message)
		endif
        

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single3 = zero2.z
		System.Single single4 = lower.z

		System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		if (boolean2 == False)
            goto INSN_1839BAF54
        endif

		UnityEngine.Debug.LogError("Attempting to set limb orientation to Vector3.zero axis") //(Object message)

		INSN_1839BAF54:
		System.Single single5 = last.z

		UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		System.Single single6 = zero3.z

		System.Boolean boolean3 = UnityEngine.Vector3.op_Equality()

		if (boolean3 == False)
            goto INSN_1839BAFD1
        endif

		UnityEngine.Debug.LogError("Attempting to set limb orientation to Vector3.zero axis") //(Object message)

		INSN_1839BAFD1:

		UnityEngine.Vector3 normalized = .normalized
		System.Single single7 = normalized.z
		this.defaultLocalDirection.z = single7

		UnityEngine.Vector3 normalized2 = .normalized
		System.Single single8 = normalized2.z
		this.defaultChildDirection.z = single8
		this.limbOrientationsSet = True
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	System.Void LimitBend(System.Single solverWeight, System.Single positionWeight)
		ulong local3 = 0

		if (this.<initiated>k__BackingField != local3)
		    UnityEngine.Transform bone1 = this.bone1

		    UnityEngine.Quaternion rotation = this.rotation
		    System.Single single = this.defaultLocalDirection.z

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform bone3 = this.bone3

		    UnityEngine.Vector3 position = single.position
		    UnityEngine.Transform bone2 = this.bone2

		    UnityEngine.Vector3 position2 = single.position
		    System.Single single2 = position2.z

		    UnityEngine.Vector3 vector32 = RootMotion.V3Tools.ClampDirection()
		    UnityEngine.Transform bone32 = this.bone3

		    UnityEngine.Quaternion rotation2 = single.rotation

		    if ( != 0)

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		        UnityEngine.Transform bone22 = this.bone2

		        UnityEngine.Quaternion rotation3 = single.rotation

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		        bone22.set_rotation()
		    endif
            
		    ulong local35 = 0

		    if (positionWeight <= local35)
                goto INSN_1839BAB17
            endif
		    UnityEngine.Transform bone23 = this.bone2

		    UnityEngine.Vector3 position3 = single.position
		    UnityEngine.Transform bone12 = this.bone1

		    UnityEngine.Vector3 position4 = single.position
		    UnityEngine.Transform bone33 = this.bone3

		    UnityEngine.Vector3 position5 = single.position
		    UnityEngine.Transform bone24 = this.bone2

		    UnityEngine.Vector3 position6 = single.position

		    [instruction error - managed method being called is null]

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.FromToRotation()
		    UnityEngine.Transform bone25 = this.bone2

		    UnityEngine.Quaternion rotation4 = single.rotation
		    UnityEngine.Transform bone26 = this.bone2

		    UnityEngine.Quaternion rotation5 = single.rotation

		    UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		    local19 = solverWeight

		    UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Lerp()

		    bone25.set_rotation()

		    INSN_1839BAB17:

		    if ( != 0)
                goto INSN_1839BAB22
            endif

		    if (positionWeight <= local35)
                goto INSN_1839BAB3D
            endif

		    INSN_1839BAB22:
		    UnityEngine.Transform bone34 = this.bone3

		    bone34.set_rotation()

		    INSN_1839BAB3D:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	UnityEngine.Vector3 GetDir(RootMotion.FinalIK.IKSolverFullBody solver)

		if ( != 0)
		      = solver.
		      =  * .
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreInitiate = solver.OnPreInitiate

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)
		        RootMotion.FinalIK.IKSolver/UpdateDelegate onPreInitiate2 = solver.OnPreInitiate

		        UnityEngine.Vector3 position = onPreInitiate.position
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node = il2cppMethodInfo.GetNode()

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		        System.Boolean boolean2 = UnityEngine.Vector3.op_Inequality()

		        if (boolean2 != False)
		            solver.OnPreUpdate = onPreInitiate
		        endif
                
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node2 = il2cppMethodInfo.GetNode()
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node3 = il2cppMethodInfo.GetNode()
		        System.Boolean initiated = solver.<initiated>k__BackingField

		        UnityEngine.Vector3 position2 = il2cppMethodInfo.position
		        UnityEngine.Vector3 iKPosition = solver.IKPosition

		        UnityEngine.Vector3 position3 = il2cppMethodInfo.position

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		        System.Single single = solver.IKPosition.z

		        UnityEngine.Vector3 position4 = il2cppMethodInfo.position
		        UnityEngine.Vector3 iKPosition2 = solver.IKPosition

		        UnityEngine.Vector3 position5 = il2cppMethodInfo.position

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node4 = il2cppMethodInfo.GetNode()
		        System.Single effectorRotationWeight = node4.effectorRotationWeight
		        ulong local52 = 0

		        if (effectorRotationWeight <= local52)
                    goto INSN_1839B9DD7
                endif
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node5 = il2cppMethodInfo.GetNode()
		          = solver.

		        UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Cross()
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node6 = il2cppMethodInfo.GetNode()
		        System.Single effectorRotationWeight2 = node6.effectorRotationWeight

		        System.Single single2 = UnityEngine.Mathf.Clamp01(effectorRotationWeight2) //(Single value)

		        INSN_1839B9DD7:
		          = solver.

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        System.Boolean boolean3 = UnityEngine.Quaternion.op_Inequality()

		        if (boolean3 == False)
                    goto INSN_1839B9EB5
                endif
		          = solver.

		        UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.FromToRotation()
		          = solver.

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		        UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()

		        INSN_1839B9EB5:

		        if (local52 >= )
                    goto INSN_1839B9F89
                endif

		        UnityEngine.Vector3 normalized = il2cppMethodInfo.normalized
		        System.Single single3 = normalized.z

		        System.Single single4 = UnityEngine.Mathf.Clamp01()
		        this. = single3
		        return this

		        INSN_1839B9F89:
		        this. = 0

		        UnityEngine.Vector3 normalized2 = il2cppMethodInfo.normalized
		    endif
            

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    System.Single single5 = zero2.z
		    this. = single5
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	UnityEngine.Vector3 OrthoToLimb(RootMotion.FinalIK.IKSolverFullBody solver, UnityEngine.Vector3 tangent)
		ulong local3 = 0
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node = tangent.GetNode()
		System.Single single = node.solverPosition.z
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node2 = tangent.GetNode()
		System.Single single2 = node2.solverPosition.z

		[instruction error - managed method being called is null]
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKConstraintBend
	UnityEngine.Vector3 OrthoToBone1(RootMotion.FinalIK.IKSolverFullBody solver, UnityEngine.Vector3 tangent)
		ulong local3 = 0
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node = tangent.GetNode()
		System.Single single = node.solverPosition.z
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node2 = tangent.GetNode()
		System.Single single2 = node2.solverPosition.z

		[instruction error - managed method being called is null]
		this. = single
		return this
		throw new System.NullReferenceException()


