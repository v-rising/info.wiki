Type: IKEffector


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	RootMotion.FinalIK.IKSolver/Node GetNode(RootMotion.FinalIK.IKSolverFullBody solver)
		RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		System.Int32 chainIndex = this.chainIndex
		RootMotion.FinalIK.FBIKChain fBIKChain = chain[chainIndex]
		RootMotion.FinalIK.IKSolver/Node[] nodes = fBIKChain.nodes
		System.Int32 nodeIndex = this.nodeIndex
		RootMotion.FinalIK.IKSolver/Node node = nodes[nodeIndex]
		return node
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Boolean get_isEndEffector()
		System.Boolean isEndEffector = this.<isEndEffector>k__BackingField
		return isEndEffector



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void set_isEndEffector(System.Boolean value)
		this.<isEndEffector>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void PinToBone(System.Single positionWeight, System.Single rotationWeight)
		UnityEngine.Transform bone = this.bone

		UnityEngine.Vector3 position = .position
		ulong local7 = 0
		System.Single single = position.z
		this.position.z = single

		System.Single single2 = UnityEngine.Mathf.Clamp(positionWeight, local7, 1) //(Single value, Single min, Single max)
		UnityEngine.Transform bone2 = this.bone
		this.positionWeight = single2

		UnityEngine.Quaternion rotation = .rotation
		ulong local14 = 0
		this.rotation = constant7

		System.Single single3 = UnityEngine.Mathf.Clamp(rotationWeight, local14, 1) //(Single value, Single min, Single max)
		this.rotationWeight = single3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void .ctor()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.position.z = single

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		ulong local6 = 0
		this.effectChildNodes = True
		this.rotation = constant8
		UnityEngine.Transform[] local7 = new UnityEngine.Transform[local6]
		this.childBones = local7

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		ulong local10 = 0
		this.planeRotationOffset = constant12
		UnityEngine.Vector3[] local11 = new UnityEngine.Vector3[local10]
		this.localPositions = local11

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		ulong local14 = 0
		this.chainIndex = 18446744073709551615
		this.plane1NodeIndex = 18446744073709551615
		this.animatedPlaneRotation = constant16
		this.plane2NodeIndex = 18446744073709551615
		this.plane3NodeIndex = 4294967295
		System.Int32[] local15 = new System.Int32[local14]
		this.childChainIndexes = local15
		ulong local16 = 0
		System.Int32[] local17 = new System.Int32[local16]
		this.childNodeIndexes = local17

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void .ctor(UnityEngine.Transform bone, UnityEngine.Transform[] childBones)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.position.z = single

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		ulong local8 = 0
		this.effectChildNodes = True
		this.rotation = constant8
		UnityEngine.Transform[] local9 = new UnityEngine.Transform[local8]
		this.childBones = local9

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		ulong local12 = 0
		this.planeRotationOffset = constant12
		UnityEngine.Vector3[] local13 = new UnityEngine.Vector3[local12]
		this.localPositions = local13

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		ulong local16 = 0
		this.chainIndex = 18446744073709551615
		this.plane1NodeIndex = 18446744073709551615
		this.animatedPlaneRotation = constant16
		this.plane2NodeIndex = 18446744073709551615
		this.plane3NodeIndex = 4294967295
		System.Int32[] local17 = new System.Int32[local16]
		this.childChainIndexes = local17
		ulong local18 = 0
		System.Int32[] local19 = new System.Int32[local18]
		this.childNodeIndexes = local19

		base..ctor()
		this.bone = bone
		this.childBones = childBones



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Boolean IsValid(RootMotion.FinalIK.IKSolver solver, System.String& message)
		UnityEngine.Transform bone = this.bone
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bone, local5) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform bone2 = this.bone

		    RootMotion.FinalIK.IKSolver/Point point = solver.GetPoint(bone2) //(Transform transform)

		    if (point != 0)
		        UnityEngine.Transform[] childBones = this.childBones
		        ulong local10 = 0
		        System.Int32 length = childBones.Length

		        if (local10 < length)
		            UnityEngine.Transform transform = childBones[local10]
		            ulong local14 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform, local14) //(Object x, Object y)

		            if (boolean2 == False)
		                local10 += 1
		            endif
                    
		            message. = "IK Effector contains a null reference."
		        else
		            UnityEngine.Transform[] childBones2 = this.childBones
		            System.Int32 length2 = childBones2.Length

		            if (local10 < length2)
		                UnityEngine.Transform transform2 = childBones2[local10]

		                RootMotion.FinalIK.IKSolver/Point point2 = solver.GetPoint(transform2) //(Transform transform)

		                if (point2 != 0)
		                    local10 += 1
		                endif
                        
		            else
		                UnityEngine.Transform planeBone1 = this.planeBone1
		                ulong local22 = 0

		                System.Boolean boolean3 = UnityEngine.Object.op_Inequality(planeBone1, local22) //(Object x, Object y)

		                if (boolean3 == False)
                            goto INSN_1850DFB66
                        endif
		                UnityEngine.Transform planeBone12 = this.planeBone1

		                RootMotion.FinalIK.IKSolver/Point point3 = solver.GetPoint(planeBone12) //(Transform transform)

		                if (point3 != 0)
                            goto INSN_1850DFB66
                        endif
		                UnityEngine.Transform planeBone13 = this.planeBone1
		            endif
                    

		            System.String name = planeBone13.name

		            System.String string = System.String.Concat("IK Effector is referencing to a bone '", name, "' that does not excist in the Node Chain.") //(String str0, String str1, String str2)
		            message. = string
		        endif
                
		        ulong local31 = 0
		        return local31

		        INSN_1850DFB66:
		        UnityEngine.Transform planeBone2 = this.planeBone2
		        ulong local34 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(planeBone2, local34) //(Object x, Object y)

		        if (boolean4 != False)
		            UnityEngine.Transform planeBone22 = this.planeBone2

		            RootMotion.FinalIK.IKSolver/Point point4 = solver.GetPoint(planeBone22) //(Transform transform)

		            if (point4 == 0)
		            endwhile
                    
		            goto INSN_1850DFC70
                    
		            UnityEngine.Transform planeBone3 = this.planeBone3
		            ulong local41 = 0

		            System.Boolean boolean5 = UnityEngine.Object.op_Inequality(planeBone3, local41) //(Object x, Object y)

		            if (boolean5 == False)
                        goto INSN_1850DFC16
                    endif
		            UnityEngine.Transform planeBone32 = this.planeBone3

		            RootMotion.FinalIK.IKSolver/Point point5 = solver.GetPoint(planeBone32) //(Transform transform)

		            if (point5 != 0)
                        goto INSN_1850DFC16
                    endif

		            INSN_1850DFC16:
		        endif
                
		    endif
            
		    message. = "IK Effector bone is null."
		    ulong local47 = 0
		    return local47
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void Initiate(RootMotion.FinalIK.IKSolverFullBody solver)
		UnityEngine.Transform bone = this.bone

		UnityEngine.Vector3 position = .position
		UnityEngine.Transform bone2 = this.bone
		System.Single single = position.z
		this.position.z = single

		UnityEngine.Quaternion rotation = .rotation
		this.rotation = constant11

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.animatedPlaneRotation = constant12
		ulong local12 = 0

		solver.GetChainAndNodeIndexes()
		UnityEngine.Transform[] childBones = this.childBones
		System.Int32 length = childBones.Length
		System.Int32[] local15 = new System.Int32[length]
		this.childChainIndexes = local15
		UnityEngine.Transform[] childBones2 = this.childBones
		System.Int32 length2 = childBones2.Length
		System.Int32[] local18 = new System.Int32[length2]
		this.childNodeIndexes = local18
		UnityEngine.Transform[] childBones3 = this.childBones

		while (local12 < childBones3.Length)
		    System.Int32[] childChainIndexes = this.childChainIndexes
		    System.Int32[] childNodeIndexes = this.childNodeIndexes
		    UnityEngine.Transform transform = childBones3[local12]

		    solver.GetChainAndNodeIndexes()
		    UnityEngine.Transform[] childBones4 = this.childBones
		    local12 += 1
		endwhile
        
		System.Int32 length3 = childBones4.Length
		UnityEngine.Vector3[] local25 = new UnityEngine.Vector3[length3]
		this.localPositions = local25
		UnityEngine.Transform planeBone1 = this.planeBone1
		this.usePlaneNodes = local12
		ulong local28 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(planeBone1, local28) //(Object x, Object y)

		if (boolean != False)
            goto INSN_1850DF80E
        endif
		this.<isEndEffector>k__BackingField = local12
		return

		INSN_1850DF80E:

		solver.GetChainAndNodeIndexes()
		UnityEngine.Transform planeBone2 = this.planeBone2
		ulong local34 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(planeBone2, local34) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1850DF8D8
        endif

		solver.GetChainAndNodeIndexes()
		UnityEngine.Transform planeBone3 = this.planeBone3
		ulong local40 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(planeBone3, local40) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1850DF8D8
        endif

		solver.GetChainAndNodeIndexes()
		this.usePlaneNodes = True

		INSN_1850DF8D8:
		this.<isEndEffector>k__BackingField = True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void ResetOffset(RootMotion.FinalIK.IKSolverFullBody solver)
		System.Int32 nodeIndex = this.nodeIndex
		System.Int32 chainIndex = this.chainIndex

		RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(chainIndex, nodeIndex) //(Int32 chainIndex, Int32 nodeIndex)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		node.offset.z = single
		ulong local9 = 0
		System.Int32[] childChainIndexes = this.childChainIndexes

		while (local9 < childChainIndexes.Length)
		    System.Int32[] childNodeIndexes = this.childNodeIndexes
		    System.Int32 int32 = childNodeIndexes[local9]
		    System.Int32 int322 = childChainIndexes[local9]

		    RootMotion.FinalIK.IKSolver/Node node2 = solver.GetNode(int322, int32) //(Int32 chainIndex, Int32 nodeIndex)

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    local9 += 1
		    System.Single single2 = zero2.z
		    node2.offset.z = single2
		    System.Int32[] childChainIndexes2 = this.childChainIndexes
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void SetToTarget()
		UnityEngine.Transform target = this.target
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(target, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform target2 = this.target

		    UnityEngine.Vector3 position = .position
		    UnityEngine.Transform target3 = this.target
		    System.Single single = position.z
		    this.position.z = single

		    UnityEngine.Quaternion rotation = .rotation
		    this.rotation = constant14
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void OnPreSolve(RootMotion.FinalIK.IKSolverFullBody solver)
		System.Single positionWeight = this.positionWeight
		ulong local4 = 0
		ulong local5 = 0

		System.Single single = UnityEngine.Mathf.Clamp(positionWeight, local4, 1) //(Single value, Single min, Single max)
		this.positionWeight = single
		ulong local8 = 0
		System.Single rotationWeight = this.rotationWeight

		System.Single single2 = UnityEngine.Mathf.Clamp(rotationWeight, local8, 1) //(Single value, Single min, Single max)
		this.rotationWeight = single2
		ulong local12 = 0
		System.Single maintainRelativePositionWeight = this.maintainRelativePositionWeight

		System.Single single3 = UnityEngine.Mathf.Clamp(maintainRelativePositionWeight, local12, 1) //(Single value, Single min, Single max)
		this.maintainRelativePositionWeight = single3
		System.Single iKPositionWeight = solver.IKPositionWeight
		System.Single local17 = iKPositionWeight * this.positionWeight
		System.Int32 nodeIndex = this.nodeIndex
		System.Int32 chainIndex = this.chainIndex
		this.posW = local17
		System.Single iKPositionWeight2 = solver.IKPositionWeight
		System.Single local21 = iKPositionWeight2 * this.rotationWeight
		this.rotW = local21

		RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(chainIndex, nodeIndex) //(Int32 chainIndex, Int32 nodeIndex)
		System.Single posW = this.posW
		node.effectorPositionWeight = posW
		System.Int32 nodeIndex2 = this.nodeIndex
		System.Int32 chainIndex2 = this.chainIndex

		RootMotion.FinalIK.IKSolver/Node node2 = solver.GetNode(chainIndex2, nodeIndex2) //(Int32 chainIndex, Int32 nodeIndex)
		System.Single rotW = this.rotW
		node2.effectorRotationWeight = rotW
		System.Int32 nodeIndex3 = this.nodeIndex
		System.Int32 chainIndex3 = this.chainIndex

		RootMotion.FinalIK.IKSolver/Node node3 = solver.GetNode(chainIndex3, nodeIndex3) //(Int32 chainIndex, Int32 nodeIndex)
		UnityEngine.Quaternion rotation = this.rotation
		node3.solverRotation = rotation

		System.Boolean isInfinity = System.Single.IsInfinity()

		if (isInfinity == False)
		    System.Single single4 = this.positionOffset.y

		    System.Boolean isInfinity2 = System.Single.IsInfinity(single4) //(Single f)

		    if (isInfinity2 == False)
		        System.Single single5 = this.positionOffset.z

		        System.Boolean isInfinity3 = System.Single.IsInfinity(single5) //(Single f)

		        if (isInfinity3 == False)
                    goto INSN_1850DFEA5
                endif
		    endif
            
		    UnityEngine.Transform bone = this.bone

		    UnityEngine.Debug.LogError("Invalid IKEffector.positionOffset (contains Infinity)! Please make sure not to set IKEffector.positionOffset to infinite values.", bone) //(Object message, Object context)

		    INSN_1850DFEA5:

		    [instruction error - managed method being called is null]

		    if (isInfinity != False)
                goto INSN_1850DFED5
            endif
		    System.Single single6 = this.positionOffset.y

		    System.Boolean isNaN = System.Single.IsNaN(single6) //(Single f)

		    if (isNaN != False)
                goto INSN_1850DFED5
            endif
		    System.Single single7 = this.positionOffset.z

		    System.Boolean isNaN2 = System.Single.IsNaN(single7) //(Single f)

		    if (isNaN2 == False)
                goto INSN_1850DFF09
            endif

		    INSN_1850DFED5:
		    UnityEngine.Transform bone2 = this.bone

		    UnityEngine.Debug.LogError("Invalid IKEffector.positionOffset (contains NaN)! Please make sure not to set IKEffector.positionOffset to NaN values.", bone2) //(Object message, Object context)

		    INSN_1850DFF09:

		    System.Single sqrMagnitude = .sqrMagnitude

		    if (sqrMagnitude <= 10000000000)
                goto INSN_1850DFF51
            endif
		    UnityEngine.Transform bone3 = this.bone

		    UnityEngine.Debug.LogError("Additive effector positionOffset detected in Full Body IK (extremely large value). Make sure you are not circularily adding to effector positionOffset each frame.", bone3) //(Object message, Object context)

		    INSN_1850DFF51:

		    System.Boolean isInfinity4 = System.Single.IsInfinity()

		    if (isInfinity4 != False)
                goto INSN_1850DFF81
            endif
		    System.Single single8 = this.position.y

		    System.Boolean isInfinity5 = System.Single.IsInfinity(single8) //(Single f)

		    if (isInfinity5 != False)
                goto INSN_1850DFF81
            endif
		    System.Single single9 = this.position.z

		    System.Boolean isInfinity6 = System.Single.IsInfinity(single9) //(Single f)

		    if (isInfinity6 == False)
                goto INSN_1850DFFAD
            endif

		    INSN_1850DFF81:

		    UnityEngine.Debug.LogError("Invalid IKEffector.position (contains Infinity)!") //(Object message)

		    INSN_1850DFFAD:
		    System.Int32 nodeIndex4 = this.nodeIndex
		    System.Int32 chainIndex4 = this.chainIndex

		    RootMotion.FinalIK.IKSolver/Node node4 = solver.GetNode(chainIndex4, nodeIndex4) //(Int32 chainIndex, Int32 nodeIndex)
		    single9 = local21
		    node4.offset.z = node4

		    if (this.effectChildNodes == False)
                goto INSN_1850E022F
            endif

		    if (solver.iterations <= 0)
                goto INSN_1850E022F
            endif
		    UnityEngine.Transform[] childBones = this.childBones
		    ulong local77 = 0

		    while (local77 < childBones.Length)
		        UnityEngine.Vector3[] localPositions = this.localPositions
		        UnityEngine.Transform transform = childBones[local77]

		        UnityEngine.Transform transform2 = transform.transform

		        UnityEngine.Vector3 position = transform.position
		        UnityEngine.Transform bone4 = this.bone

		        UnityEngine.Transform transform3 = bone4.transform

		        UnityEngine.Vector3 position2 = bone4.position
		        System.Single single10 = position2.z
		        local21 = single9
		        System.Int32 0 = 0
		        localPositions[1] = single10
		        System.Int32[] childChainIndexes = this.childChainIndexes
		        System.Int32[] childNodeIndexes = this.childNodeIndexes
		        System.Int32 int32 = childChainIndexes[local77]
		        System.Int32 int322 = childNodeIndexes[local77]

		        RootMotion.FinalIK.IKSolver/Node node5 = solver.GetNode(int32, int322) //(Int32 chainIndex, Int32 nodeIndex)
		        single9 = local21
		        local77 += 1
		        node5.offset.z = node5
		        UnityEngine.Transform[] childBones2 = this.childBones
		    endwhile
            

		    if (this.usePlaneNodes == False)
                goto INSN_1850E0383
            endif
		    System.Single maintainRelativePositionWeight2 = this.maintainRelativePositionWeight

		    if (maintainRelativePositionWeight2 <= local5)
                goto INSN_1850E0383
            endif
		    UnityEngine.Transform planeBone2 = this.planeBone2

		    UnityEngine.Vector3 position3 = childBones2.position
		    UnityEngine.Transform planeBone1 = this.planeBone1

		    UnityEngine.Vector3 position4 = childBones2.position
		    local21 = single9
		    UnityEngine.Transform planeBone3 = this.planeBone3

		    UnityEngine.Vector3 position5 = childBones2.position
		    UnityEngine.Transform planeBone12 = this.planeBone1

		    UnityEngine.Vector3 position6 = childBones2.position
		    maintainRelativePositionWeight2 = local21
		    local21 = single9

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		    this.animatedPlaneRotation = constant71

		    INSN_1850E0383:
		    this.firstUpdate = True
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void OnPostWrite()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.positionOffset.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	UnityEngine.Quaternion GetPlaneRotation(RootMotion.FinalIK.IKSolverFullBody solver)
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node = il2cppMethodInfo.GetNode()
		  = solver.
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node2 = il2cppMethodInfo.GetNode()
		  = solver.
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node3 = il2cppMethodInfo.GetNode()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		    this. = constant10
		    return this
		endif
        

		RootMotion.Warning.Log()

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	System.Void Update(RootMotion.FinalIK.IKSolverFullBody solver)

		if (this.firstUpdate != False)
		    UnityEngine.Transform bone = this.bone

		    UnityEngine.Vector3 position = this.position
		    System.Int32 nodeIndex = this.nodeIndex
		    System.Int32 chainIndex = this.chainIndex

		    RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(chainIndex, nodeIndex) //(Int32 chainIndex, Int32 nodeIndex)
		    System.Single single = node.offset.z
		    this.animatedPosition.z = single
		    this.firstUpdate = False
		endif
        
		System.Int32 nodeIndex2 = this.nodeIndex
		System.Int32 chainIndex2 = this.chainIndex

		RootMotion.FinalIK.IKSolver/Node node2 = solver.GetNode(chainIndex2, nodeIndex2) //(Int32 chainIndex, Int32 nodeIndex)
		ulong local15 = 0

		UnityEngine.Vector3 position2 = solver.GetPosition()
		System.Single single2 = this.position.z
		System.Single posW = this.posW
		System.Single single3 = position2.z

		System.Single single4 = UnityEngine.Mathf.Clamp01(posW) //(Single value)
		node2.solverPosition.z = single3

		if (this.effectChildNodes == local15)
            goto INSN_1850E0A07
        endif
		UnityEngine.Transform[] childBones = this.childBones

		while (local15 < childBones.Length)
		    System.Int32[] childChainIndexes = this.childChainIndexes
		    System.Int32[] childNodeIndexes = this.childNodeIndexes
		    System.Int32 int32 = childNodeIndexes[local15]
		    System.Int32 int322 = childChainIndexes[local15]

		    RootMotion.FinalIK.IKSolver/Node node3 = solver.GetNode(int322, int32) //(Int32 chainIndex, Int32 nodeIndex)
		    System.Int32[] childChainIndexes2 = this.childChainIndexes
		    System.Int32[] childNodeIndexes2 = this.childNodeIndexes
		    System.Int32 int323 = childNodeIndexes2[local15]
		    System.Int32 int324 = childChainIndexes2[local15]

		    RootMotion.FinalIK.IKSolver/Node node4 = solver.GetNode(int324, int323) //(Int32 chainIndex, Int32 nodeIndex)
		    System.Int32 nodeIndex3 = this.nodeIndex
		    System.Int32 chainIndex3 = this.chainIndex

		    RootMotion.FinalIK.IKSolver/Node node5 = solver.GetNode(chainIndex3, nodeIndex3) //(Int32 chainIndex, Int32 nodeIndex)
		    UnityEngine.Vector3[] localPositions = this.localPositions
		    System.Int32 0 = 0
		    System.Single single5 = node5.solverPosition.z
		    System.Single posW2 = this.posW

		    System.Single single6 = UnityEngine.Mathf.Clamp01(posW2) //(Single value)
		    local15 += 1
		    node3.solverPosition.z = single5
		    UnityEngine.Transform[] childBones2 = this.childBones
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKEffector
	UnityEngine.Vector3 GetPosition(RootMotion.FinalIK.IKSolverFullBody solver, UnityEngine.Quaternion& planeRotationOffset)

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		il2cppMethodInfo. = constant1

		if ( != 0)
		    ulong local5 = 0

		    if (local5 < )
		        UnityEngine.Vector3 iKPosition = solver.IKPosition

		        UnityEngine.Vector3 position = this.position
		        RootMotion.FinalIK.FBIKChain[] chain = solver.chain

		        UnityEngine.Vector3 position2 = this.position
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node = planeRotationOffset.GetNode()
		          = solver.
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node2 = planeRotationOffset.GetNode()
		          = solver.
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node3 = planeRotationOffset.GetNode()

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		        System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		        if (boolean == False)

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		        else

		            RootMotion.Warning.Log()
		            ulong local33 = 0

		            UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		        endif
                
		          = solver.

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		        il2cppMethodInfo. = constant16
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node4 = planeRotationOffset.GetNode()

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply(planeRotationOffset, local33) //(Quaternion rotation, Vector3 point)

		        UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		          = solver.

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Lerp()
		        il2cppMethodInfo. = constant22
		          = solver.
		          = solver.

		        RootMotion.FinalIK.IKSolver/Node node5 = planeRotationOffset.GetNode()
		        System.Single single = node5.offset.z
		          = solver.

		        System.Single single2 = UnityEngine.Mathf.Clamp01()
		        this. = single
		        return this
		    endif
            
		      = solver.
		endif
        
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node6 = planeRotationOffset.GetNode()
		throw new System.NullReferenceException()


