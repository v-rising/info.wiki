Type: FBIKChain


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void .ctor()
		this.pull = 1
		ulong local1 = 0
		this.reach = 0.1
		this.reachSmoothing = 1
		this.pushSmoothing = 1
		RootMotion.FinalIK.IKSolver/Node[] local2 = new RootMotion.FinalIK.IKSolver/Node[local1]
		this.nodes = local2
		ulong local3 = 0
		System.Int32[] local4 = new System.Int32[local3]
		this.children = local4
		ulong local5 = 0
		RootMotion.FinalIK.FBIKChain/ChildConstraint[] local6 = new RootMotion.FinalIK.FBIKChain/ChildConstraint[local5]
		this.childConstraints = local6
		RootMotion.FinalIK.IKConstraintBend iKConstraintBend = new RootMotion.FinalIK.IKConstraintBend()

		iKConstraintBend..ctor()
		this.bendConstraint = iKConstraintBend

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void .ctor(System.Single pin, System.Single pull, UnityEngine.Transform[] nodeTransforms)
		this.pull = 1
		ulong local4 = 0
		this.reach = 0.1
		this.reachSmoothing = 1
		this.pushSmoothing = 1
		RootMotion.FinalIK.IKSolver/Node[] local5 = new RootMotion.FinalIK.IKSolver/Node[local4]
		this.nodes = local5
		ulong local6 = 0
		System.Int32[] local7 = new System.Int32[local6]
		this.children = local7
		ulong local8 = 0
		RootMotion.FinalIK.FBIKChain/ChildConstraint[] local9 = new RootMotion.FinalIK.FBIKChain/ChildConstraint[local8]
		this.childConstraints = local9
		RootMotion.FinalIK.IKConstraintBend iKConstraintBend = new RootMotion.FinalIK.IKConstraintBend()

		iKConstraintBend..ctor()
		this.bendConstraint = iKConstraintBend
		ulong local12 = 0

		base.FieldGetter(local12, null, nodeTransforms) //(String typeName, String fieldName, Object& val)
		this.pin = pin
		this.pull = pull
		System.Int32 length = nodeTransforms.Length
		RootMotion.FinalIK.IKSolver/Node[] local14 = new RootMotion.FinalIK.IKSolver/Node[length]
		this.nodes = local14
		ulong local15 = 0
		System.Int32 length2 = nodeTransforms.Length

		if (local15 < length2)
		    UnityEngine.Transform transform = nodeTransforms[local15]
		    RootMotion.FinalIK.IKSolver/Node node = new RootMotion.FinalIK.IKSolver/Node()

		    node..ctor(transform) //(Transform transform)

		    if (node != 0)
		          = transform.

		        if (node == 0)
                    goto INSN_185181345
                endif
		    endif
            
		    node. = node
		    local15 += 1
		endif
        
		ulong local20 = 0
		System.Int32[] local21 = new System.Int32[local20]
		this.children = local21
		throw new System.NullReferenceException()

		INSN_185181345:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void SetNodes(UnityEngine.Transform[] boneTransforms)
		System.Int32 length = boneTransforms.Length
		RootMotion.FinalIK.IKSolver/Node[] local3 = new RootMotion.FinalIK.IKSolver/Node[length]
		this.nodes = local3
		ulong local4 = 0
		System.Int32 length2 = boneTransforms.Length

		if (local4 < length2)
		    RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		    UnityEngine.Transform local7 = boneTransforms[]
		    RootMotion.FinalIK.IKSolver/Node node = new RootMotion.FinalIK.IKSolver/Node()

		    node..ctor(local7) //(Transform transform)

		    if (node != 0)

		        if (node == 0)
                    goto INSN_18517FE0D
                endif
		    endif
            
		    node. = node
		    local4 += 1
		endif
        
		return

		INSN_18517FE0D:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Int32 GetNodeIndex(UnityEngine.Transform boneTransform)
		RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		ulong local3 = 0

		while (local3 < nodes.Length)
		    RootMotion.FinalIK.IKSolver/Node node = nodes[local3]
		    UnityEngine.Transform transform = node.transform

		    System.Boolean boolean = UnityEngine.Object.op_Equality(transform, boneTransform) //(Object x, Object y)

		    if (boolean == False)
		        RootMotion.FinalIK.IKSolver/Node[] nodes2 = this.nodes
		        local3 += 1
		    endwhile
            
		    goto INSN_18517EA7B
            
		    return local3

		    INSN_18517EA7B:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Boolean IsValid(System.String& message)
		RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes

		if (nodes.Length != 0)
		    ulong local3 = 0
		    System.Int32 length = nodes.Length

		    if (local3 < length)
		        RootMotion.FinalIK.IKSolver/Node node = nodes[local3]
		        UnityEngine.Transform transform = node.transform
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local8) //(Object x, Object y)

		        if (boolean == False)
		            local3 += 1
		        endif
                
		        message. = "Node transform is null in FBIK chain."
		        ulong local10 = 0
		        return local10
		    endif
            
		endif
        
		message. = "FBIK chain contains no nodes."
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void Initiate(RootMotion.FinalIK.IKSolverFullBody solver)
		RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 length = nodes.Length

		if (local4 < length)
		    RootMotion.FinalIK.IKSolver/Node node = nodes[local3]
		    UnityEngine.Transform transform = node.transform

		    UnityEngine.Vector3 position = .position
		    local3 += 1
		    System.Single single = position.z
		    node.solverPosition.z = single
		endif
        

		this.CalculateBoneLengths(solver) //(IKSolverFullBody solver)
		RootMotion.FinalIK.FBIKChain/ChildConstraint[] childConstraints = this.childConstraints
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 length2 = childConstraints.Length

		if (local13 >= length2)
            goto INSN_18517EB91
        endif
		RootMotion.FinalIK.FBIKChain/ChildConstraint childConstraint = childConstraints[local14]

		childConstraint.Initiate(solver) //(IKSolverFullBody solver)
		local14 += 1

		INSN_18517EB91:
		RootMotion.FinalIK.IKSolver/Node[] nodes2 = this.nodes

		if (nodes2.Length != 3)
            goto INSN_18517EC1C
        endif
		RootMotion.FinalIK.IKConstraintBend bendConstraint = this.bendConstraint
		RootMotion.FinalIK.IKSolver/Node local20 = nodes2[0]
		UnityEngine.Transform transform2 = local20.transform
		RootMotion.FinalIK.IKSolver/Node local22 = nodes2[1]
		RootMotion.FinalIK.IKSolver/Node local23 = nodes2[2]
		UnityEngine.Transform transform3 = local22.transform
		UnityEngine.Transform transform4 = local23.transform

		bendConstraint.SetBones(transform2, transform3, transform4) //(Transform bone1, Transform bone2, Transform bone3)
		RootMotion.FinalIK.IKConstraintBend bendConstraint2 = this.bendConstraint

		bendConstraint2.Initiate(solver) //(IKSolverFullBody solver)

		INSN_18517EC1C:
		System.Int32[] children = this.children
		System.Int32 length3 = children.Length
		System.Single[] local31 = new System.Single[length3]
		this.crossFades = local31
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void ReadPose(RootMotion.FinalIK.IKSolverFullBody solver, System.Boolean fullBody)

		if (this.initiated != False)
		    RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		    ulong local4 = 0

		    while (local4 < nodes.Length)
		        RootMotion.FinalIK.IKSolver/Node node = nodes[local4]
		        UnityEngine.Transform transform = node.transform

		        UnityEngine.Vector3 position = .position
		        RootMotion.FinalIK.IKSolver/Node[] nodes2 = this.nodes
		        RootMotion.FinalIK.IKSolver/Node node2 = nodes2[local4]
		        System.Single single = node2.offset.z
		        System.Single single2 = position.z
		        local4 += 1
		        node.solverPosition.z = single
		        RootMotion.FinalIK.IKSolver/Node[] nodes3 = this.nodes
		    endwhile
            

		    this.CalculateBoneLengths(solver) //(IKSolverFullBody solver)

		    if (fullBody == False)
                goto INSN_18517FBBC
            endif
		    RootMotion.FinalIK.FBIKChain/ChildConstraint[] childConstraints = this.childConstraints

		    while (local4 < childConstraints.Length)
		        RootMotion.FinalIK.FBIKChain/ChildConstraint childConstraint = childConstraints[local4]

		        childConstraint.OnPreSolve(solver) //(IKSolverFullBody solver)
		        RootMotion.FinalIK.FBIKChain/ChildConstraint[] childConstraints2 = this.childConstraints
		        local4 += 1

		        if (childConstraints2 == 0)
		        endwhile
                
		        goto INSN_18517F7F8
                

		        INSN_18517F7F8:
		        System.Int32[] children = this.children
		        System.Int32 length = children.Length

		        if (length == 0)
                    goto INSN_18517F9FF
                endif
		        RootMotion.FinalIK.IKSolver/Node[] nodes4 = this.nodes
		        System.Int32 length2 = nodes4.Length
		        System.Int32 local23 = length2 - 1
		        RootMotion.FinalIK.IKSolver/Node node3 = nodes4[local23]

		        while (local4 < length)
		            RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		            System.Int32 int32 = children[local4]
		            RootMotion.FinalIK.FBIKChain fBIKChain = chain[int32]
		            RootMotion.FinalIK.IKSolver/Node[] nodes5 = fBIKChain.nodes
		            RootMotion.FinalIK.IKSolver/Node local30 = nodes5[0]
		            System.Single pull = fBIKChain.pull
		            local4 += 1
		            System.Single local32 = pull * local30.effectorPositionWeight
		        endwhile
                
		        local32 = local25

		        System.Single single3 = UnityEngine.Mathf.Clamp(local32, 1, Infinity) //(Single value, Single min, Single max)
		        System.Int32[] children2 = this.children

		        while (local4 < children2.Length)
		            RootMotion.FinalIK.FBIKChain[] chain2 = solver.chain
		            System.Int32 int322 = children2[local4]
		            RootMotion.FinalIK.FBIKChain fBIKChain2 = chain2[int322]
		            RootMotion.FinalIK.IKSolver/Node[] nodes6 = fBIKChain2.nodes
		            RootMotion.FinalIK.IKSolver/Node local40 = nodes6[0]
		            System.Single[] crossFades = this.crossFades
		            System.Single pull2 = fBIKChain2.pull
		            local4 += 1
		            System.Single local43 = pull2 * local40.effectorPositionWeight
		            crossFades[0] = local43
		            System.Int32[] children3 = this.children

		            if (children3 == 0)
		            endwhile
                    
		            goto INSN_18517F9FF
                    

		            INSN_18517F9FF:
		            this.pullParentSum = local4
		            ulong local45 = 0
		            System.Int32 length3 = children3.Length

		            if (local4 >= length3)
                        goto INSN_18517FA73
                    endif
		            RootMotion.FinalIK.FBIKChain[] chain3 = solver.chain
		            System.Int32 int323 = children3[local4]
		            RootMotion.FinalIK.FBIKChain fBIKChain3 = chain3[int323]
		            System.Single pull3 = fBIKChain3.pull
		            local4 += 1
		            this.pullParentSum = pull3

		            INSN_18517FA73:

		            System.Single single4 = UnityEngine.Mathf.Clamp(pull3, 1, Infinity) //(Single value, Single min, Single max)
		            RootMotion.FinalIK.IKSolver/Node[] nodes7 = this.nodes
		            this.pullParentSum = single4

		            if (nodes7.Length == 3)
                        goto INSN_18517FAA3
                    endif

		            INSN_18517FAA3:
		            RootMotion.FinalIK.IKSolver/Node local56 = nodes7[2]
		            System.Single effectorPositionWeight = local56.effectorPositionWeight

		            System.Single single5 = UnityEngine.Mathf.Clamp(effectorPositionWeight, local45, 1) //(Single value, Single min, Single max)
		            this.reachForce = single5
		            System.Single push = this.push

		            if (push <= local45)
                        goto INSN_18517FBBC
                    endif
		            RootMotion.FinalIK.IKSolver/Node[] nodes8 = this.nodes
		            System.Int32 length4 = nodes8.Length

		            if (length4 <= 1)
                        goto INSN_18517FBBC
                    endif
		            RootMotion.FinalIK.IKSolver/Node local63 = nodes8[0]
		            UnityEngine.Transform transform2 = local63.transform

		            UnityEngine.Vector3 position2 = .position
		            RootMotion.FinalIK.IKSolver/Node[] nodes9 = this.nodes
		            System.Single single6 = position2.z
		            System.Int32 length5 = nodes9.Length
		            System.Int32 local70 = length5 - 1
		            RootMotion.FinalIK.IKSolver/Node node4 = nodes9[local70]
		            UnityEngine.Transform transform3 = node4.transform

		            UnityEngine.Vector3 position3 = .position
		            System.Single single7 = position3.z

		            System.Single single8 = UnityEngine.Vector3.Distance()
		            this.distance = single8

		            INSN_18517FBBC:
		        endif
                
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void CalculateBoneLengths(RootMotion.FinalIK.IKSolverFullBody solver)
		ulong local3 = 0
		RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		this.length = local3
		System.Int32 length = nodes.Length

		if (local3 < length)
		    RootMotion.FinalIK.IKSolver/Node node = nodes[local3]
		    UnityEngine.Transform transform = node.transform

		    UnityEngine.Vector3 position = nodes.position
		    RootMotion.FinalIK.IKSolver/Node[] nodes2 = this.nodes
		    System.Int32 1 = 1
		    RootMotion.FinalIK.IKSolver/Node node2 = nodes2[]
		    UnityEngine.Transform transform2 = node2.transform

		    UnityEngine.Vector3 position2 = .position

		    System.Single single = UnityEngine.Vector3.Distance()
		    node.length = single
		    RootMotion.FinalIK.IKSolver/Node[] nodes3 = this.nodes
		    RootMotion.FinalIK.IKSolver/Node node3 = nodes3[local3]
		    System.Single length2 = node3.length
		    this.length = length2
		    RootMotion.FinalIK.IKSolver/Node node4 = nodes3[local3]

		    if (node4 != 0)
		        local3 += 1
		    endif
            
		    System.String[] local25 = new System.String[5]
		    local25[0] = "Bone "
		    RootMotion.FinalIK.IKSolver/Node[] nodes4 = this.nodes
		    RootMotion.FinalIK.IKSolver/Node node5 = nodes4[local3]
		    UnityEngine.Transform transform3 = node5.transform

		    System.String name = transform3.name
		    local25[1] = name
		    local25[2] = " - "
		    RootMotion.FinalIK.IKSolver/Node[] nodes5 = this.nodes
		    System.Int32 1 = 1
		    RootMotion.FinalIK.IKSolver/Node node6 = nodes5[]
		    UnityEngine.Transform transform4 = node6.transform

		    System.String name2 = transform4.name
		    local25[3] = name2
		    local25[4] = " length is zero, can not solve."

		    System.String string = System.String.Concat(local25) //(String[] values)
		    RootMotion.FinalIK.IKSolver/Node[] nodes6 = this.nodes
		    RootMotion.FinalIK.IKSolver/Node node7 = nodes6[local3]
		    UnityEngine.Transform transform5 = node7.transform
		    ulong local42 = 0

		    RootMotion.Warning.Log(string, transform5, local42) //(String message, Transform context, Boolean logInEditMode)
		    return
		endif
        
		System.Int32[] children = this.children

		if (local3 < children.Length)
		    RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		    System.Int32 int32 = children[local3]
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain[int32]
		    RootMotion.FinalIK.IKSolver/Node[] nodes7 = fBIKChain.nodes
		    RootMotion.FinalIK.IKSolver/Node local48 = nodes7[0]
		    UnityEngine.Transform transform6 = local48.transform

		    UnityEngine.Vector3 position3 = local48.position
		    RootMotion.FinalIK.IKSolver/Node[] nodes8 = this.nodes
		    System.Int32 length3 = nodes8.Length
		    System.Int32 local55 = length3 - 1
		    RootMotion.FinalIK.IKSolver/Node node8 = nodes8[local55]
		    UnityEngine.Transform transform7 = node8.transform

		    UnityEngine.Vector3 position4 = local55.position

		    System.Single magnitude = local55.magnitude
		    fBIKChain.rootLength = magnitude
		    System.Int32[] children2 = this.children
		    RootMotion.FinalIK.FBIKChain[] chain2 = solver.chain
		    System.Int32 int322 = children2[local3]
		    RootMotion.FinalIK.FBIKChain fBIKChain2 = chain2[int322]

		    if (fBIKChain2 != 0)
		        local3 += 1

		        if (children2 != 0)
                    goto INSN_18517E2A0
                endif
		    endwhile
            
		    goto INSN_18517E447
            
		else
		    RootMotion.FinalIK.IKSolver/Node[] nodes9 = this.nodes

		    if (nodes9.Length == 3)
		        RootMotion.FinalIK.IKSolver/Node local69 = nodes9[0]
		        System.Single length4 = local69.length
		        this.sqrMag1 = length4
		        RootMotion.FinalIK.IKSolver/Node local71 = nodes9[1]
		        System.Single length5 = local71.length
		        this.sqrMag2 = length5
		        this.sqrMagDif = length4
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void Reach(RootMotion.FinalIK.IKSolverFullBody solver)
		ulong local2 = 0

		if (this.initiated != local2)
		    System.Int32[] children = this.children
		    ulong local4 = 0

		    while (local4 < children.Length)
		        RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		        System.Int32 int32 = children[local4]
		        RootMotion.FinalIK.FBIKChain fBIKChain = chain[int32]

		        fBIKChain.Reach(solver) //(IKSolverFullBody solver)
		        System.Int32[] children2 = this.children
		        local4 += 1
		    endwhile
            
		    ulong local10 = 0

		    if (local10 >= this.reachForce)
                goto INSN_18517F59B
            endif
		    RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		    RootMotion.FinalIK.IKSolver/Node local12 = nodes[2]
		    RootMotion.FinalIK.IKSolver/Node local13 = nodes[0]

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		    if (boolean != False)
                goto INSN_18517F59B
            endif

		    System.Single magnitude = local13.magnitude
		    System.Single reachForce = this.reachForce
		    reachForce = magnitude

		    System.Single single = UnityEngine.Mathf.Clamp(reachForce, 1, reachForce) //(Single value, Single min, Single max)
		    single = local27

		    System.Single single2 = UnityEngine.Mathf.Clamp(single, -1, 1) //(Single value, Single min, Single max)
		    RootMotion.FinalIK.FBIKChain/Smoothing reachSmoothing = this.reachSmoothing
		    local27 = single2

		    if (reachSmoothing != 1)
                goto INSN_18517F473
            endif

		    INSN_18517F473:

		    if (reachSmoothing != 2)
                goto INSN_18517F480
            endif

		    INSN_18517F480:
		    ulong local32 = 0
		    single2 = local27

		    System.Single single3 = UnityEngine.Mathf.Clamp(single2, local32, magnitude) //(Single value, Single min, Single max)
		    magnitude = single3
		    RootMotion.FinalIK.IKSolver/Node[] nodes2 = this.nodes
		    RootMotion.FinalIK.IKSolver/Node local35 = nodes2[0]
		    local27 = single3
		    System.Single single4 = local35.solverPosition.z
		    local35.solverPosition.z = single4
		    RootMotion.FinalIK.IKSolver/Node[] nodes3 = this.nodes
		    RootMotion.FinalIK.IKSolver/Node local38 = nodes3[2]
		    System.Single single5 = local38.solverPosition.z
		    local27 = magnitude
		    local38.solverPosition.z = single5

		    INSN_18517F59B:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	UnityEngine.Vector3 Push(RootMotion.FinalIK.IKSolverFullBody solver)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		ulong local6 = 0

		while (local6 < )

		    UnityEngine.Vector3 vector3 = onPreUpdate.Push(local6) //(IKSolverFullBody solver)
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate2 = solver.OnPreUpdate
		    local6 += 1
		endwhile
        
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostInitiate = solver.OnPostInitiate
		System.IntPtr invoke_impl = onPostInitiate.invoke_impl
		System.IntPtr local14 = invoke_impl - 1
		il2cppMethodInfo. = invoke_impl
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostInitiate2 = solver.OnPostInitiate
		System.IntPtr invoke_impl2 = onPostInitiate2.invoke_impl
		ulong local17 = 0

		if (local17 >= )
            goto INSN_18517F17B
        endif
		System.IntPtr delegate_trampoline = onPostInitiate2.delegate_trampoline
		System.Object m_target = onPostInitiate2.m_target
		  = m_target.
		  = delegate_trampoline.
		  = delegate_trampoline.

		System.Single magnitude = m_target.magnitude

		if (m_target == 0)
            goto INSN_18517F17B
        endif
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreInitiate = solver.OnPreInitiate

		if (onPreInitiate != 1)
            goto INSN_18517F08D
        endif

		INSN_18517F08D:

		if (onPreInitiate != 2)
            goto INSN_18517F09D
        endif

		INSN_18517F09D:
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostInitiate3 = solver.OnPostInitiate
		System.Object m_target2 = onPostInitiate3.m_target
		  = m_target2.
		  = m_target2.
		m_target2. = onPreInitiate
		this. = onPreInitiate
		return this

		INSN_18517F17B:

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void SolveTrigonometric(RootMotion.FinalIK.IKSolverFullBody solver, System.Boolean calculateBendDirection)
		ulong local3 = 0

		if (this.initiated != local3)
		    System.Int32[] children = this.children
		    ulong local5 = 0

		    while (local5 < children.Length)
		        RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		        System.Int32 int32 = children[local5]
		        RootMotion.FinalIK.FBIKChain fBIKChain = chain[int32]

		        fBIKChain.SolveTrigonometric(solver, calculateBendDirection) //(IKSolverFullBody solver, Boolean calculateBendDirection)
		        System.Int32[] children2 = this.children
		        local5 += 1
		    endwhile
            
		    RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes

		    if (nodes.Length != 3)
                goto INSN_185180850
            endif
		    RootMotion.FinalIK.IKSolver/Node local12 = nodes[2]
		    RootMotion.FinalIK.IKSolver/Node local13 = nodes[0]

		    System.Single magnitude = local13.magnitude

		    if (local13 == 0)
                goto INSN_185180850
            endif
		    System.Single length = this.length
		    System.Single local21 = length * 0.99999
		    ulong local22 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(magnitude, local22, local21) //(Single value, Single min, Single max)

		    if (calculateBendDirection == False)
                goto INSN_1851805F0
            endif
		    RootMotion.FinalIK.IKConstraintBend bendConstraint = this.bendConstraint

		    if (bendConstraint.<initiated>k__BackingField == False)
                goto INSN_1851805F0
            endif

		    UnityEngine.Vector3 dir = local13.GetDir()

		    INSN_1851805F0:
		    RootMotion.FinalIK.IKSolver/Node[] nodes2 = this.nodes
		    RootMotion.FinalIK.IKSolver/Node local29 = nodes2[1]
		    RootMotion.FinalIK.IKSolver/Node local30 = nodes2[0]
		    local21 = single
		    System.Single sqrMag1 = this.sqrMag1
		    magnitude = single
		    System.Single local35 = magnitude * 0.5
		    ulong local36 = 0

		    System.Single single2 = UnityEngine.Mathf.Clamp(sqrMag1, local36, Infinity) //(Single value, Single min, Single max)

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		    if (boolean != False)
                goto INSN_1851807AA
            endif

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		    INSN_1851807AA:

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    RootMotion.FinalIK.IKSolver/Node[] nodes3 = this.nodes
		    RootMotion.FinalIK.IKSolver/Node local54 = nodes3[1]
		    RootMotion.FinalIK.IKSolver/Node local55 = nodes3[0]
		    System.Single single3 = local55.solverPosition.z
		    local54.solverPosition.z = single3

		    INSN_185180850:
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void Stage1(RootMotion.FinalIK.IKSolverFullBody solver)
		ulong local2 = 0
		System.Int32[] children = this.children

		while (local2 < children.Length)
		    RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		    System.Int32 int32 = children[local2]
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain[int32]

		    fBIKChain.Stage1(solver) //(IKSolverFullBody solver)
		    System.Int32[] children2 = this.children
		    local2 += 1
		endwhile
        
		RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes

		if (children2.Length == local2)
            goto INSN_185180E00
        endif
		System.Int32 length = nodes.Length
		System.Int32 local11 = length - 1
		RootMotion.FinalIK.IKSolver/Node node = nodes[local11]
		System.Single single = node.solverPosition.z
		RootMotion.FinalIK.FBIKChain/ChildConstraint[] childConstraints = this.childConstraints

		if (local2 < childConstraints.Length)
		    RootMotion.FinalIK.FBIKChain/ChildConstraint childConstraint = childConstraints[local2]

		    childConstraint.Solve(solver) //(IKSolverFullBody solver)
		    RootMotion.FinalIK.FBIKChain/ChildConstraint[] childConstraints2 = this.childConstraints
		    local2 += 1

		    if (childConstraints2 == 0)
		    endwhile
            
		    goto INSN_185180A51
            
		else
		    System.Int32[] children3 = this.children
		    ulong local19 = 0

		    if (local2 < children3.Length)
		        RootMotion.FinalIK.FBIKChain[] chain2 = solver.chain
		        System.Int32 length2 = chain2.Length
		        System.Int32 int322 = children3[local2]
		        RootMotion.FinalIK.FBIKChain fBIKChain2 = chain2[int322]
		        RootMotion.FinalIK.IKSolver/Node[] nodes2 = fBIKChain2.nodes
		        RootMotion.FinalIK.IKSolver/Node local25 = nodes2[0]
		        System.Single single2 = local25.solverPosition.z
		        System.Single rootLength = fBIKChain2.rootLength

		        if (rootLength > local19)
		            RootMotion.FinalIK.IKSolver/Node[] nodes3 = this.nodes
		            System.Int32 length3 = nodes3.Length
		            System.Int32 local30 = length3 - 1
		            RootMotion.FinalIK.IKSolver/Node node2 = nodes3[local30]
		            RootMotion.FinalIK.IKSolver/Node[] nodes4 = fBIKChain2.nodes
		            RootMotion.FinalIK.IKSolver/Node local33 = nodes4[0]
		            System.Int32 int323 = children3[local2]
		            RootMotion.FinalIK.FBIKChain fBIKChain3 = chain2[int323]
		            System.Single single3 = local33.solverPosition.z
		            System.Single single4 = node2.solverPosition.z

		            UnityEngine.Vector3 normalized = local33.normalized
		            System.Single single5 = normalized.z
		            local37 = single4
		        endif
                
		        System.Single pullParentSum = this.pullParentSum

		        if (pullParentSum <= local19)
                    goto INSN_185180D49
                endif
		        RootMotion.FinalIK.IKSolver/Node[] nodes5 = this.nodes
		        System.Int32 length4 = nodes5.Length
		        System.Int32 local46 = length4 - 1
		        RootMotion.FinalIK.IKSolver/Node node3 = nodes5[local46]
		        System.Single single6 = node3.solverPosition.z
		        System.Int32[] children4 = this.children
		        RootMotion.FinalIK.FBIKChain[] chain3 = solver.chain
		        System.Int32 int324 = children4[local2]
		        RootMotion.FinalIK.FBIKChain fBIKChain4 = chain3[int324]

		        INSN_185180D49:
		        System.Int32[] children5 = this.children
		        local2 += 1

		        if (children5 == 0)
		        endwhile
                
		        goto INSN_185180D65
                
		    else
		        RootMotion.FinalIK.IKSolver/Node[] nodes6 = this.nodes
		        System.Int32 length5 = nodes6.Length
		        System.Int32 local57 = length5 - 1
		        RootMotion.FinalIK.IKSolver/Node node4 = nodes6[local57]
		        ulong local59 = 0
		        System.Single single7 = node4.solverPosition.z
		        System.Single single8 = this.pin

		        System.Single single9 = UnityEngine.Mathf.Clamp01(single8) //(Single value)

		        INSN_185180E00:
		          = local59.
		        System.Single local63 = single7 - 1
		          = single7.

		        this.ForwardReach()
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void Stage2(RootMotion.FinalIK.IKSolverFullBody solver, UnityEngine.Vector3 position)
		System.Single single = position.z

		this.BackwardReach()
		System.Int32 iterations = solver.iterations
		System.Int32 2 = 2
		System.Int32 4 = 4

		System.Int32 int32 = UnityEngine.Mathf.Clamp(iterations, 2, 4) //(Int32 value, Int32 min, Int32 max)
		RootMotion.FinalIK.FBIKChain/ChildConstraint[] childConstraints = this.childConstraints

		if (childConstraints.Length != 0)

		    if (int32 > 0)

		        this.SolveConstraintSystems(solver) //(IKSolverFullBody solver)

		        if (int32 == 0)
		        endif
                
		        System.Int32[] children = this.children
		        ulong local11 = 0

		        while (local11 < children.Length)
		            RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		            System.Int32 int322 = children[local11]
		            RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		            System.Int32 length = nodes.Length
		            System.Int32 local16 = length - 1
		            RootMotion.FinalIK.IKSolver/Node node = nodes[local16]
		            RootMotion.FinalIK.FBIKChain fBIKChain = chain[int322]
		            System.Single single2 = node.solverPosition.z

		            fBIKChain.Stage2()
		            System.Int32[] children2 = this.children
		            local11 += 1
		        endwhile
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void SolveConstraintSystems(RootMotion.FinalIK.IKSolverFullBody solver)

		this.SolveChildConstraints(solver) //(IKSolverFullBody solver)
		System.Int32[] children = this.children
		ulong local4 = 0

		while (local4 < children.Length)
		    RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		    System.Int32 length = nodes.Length
		    System.Int32 local8 = length - 1
		    RootMotion.FinalIK.IKSolver/Node node = nodes[local8]
		    RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		    System.Int32 int32 = children[local4]
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain[int32]
		    RootMotion.FinalIK.IKSolver/Node[] nodes2 = fBIKChain.nodes
		    RootMotion.FinalIK.IKSolver/Node local14 = nodes2[0]
		    System.Single[] crossFades = this.crossFades
		    System.Single single = crossFades[local4]
		    ulong local18 = 0
		    System.Single single2 = local14.solverPosition.z

		    System.Single magnitude = .magnitude

		    if (node != 0)

		        if (node != 0)
		            System.Single single3 = node.solverPosition.z
		            local20 = single
		            node.solverPosition.z = single3
		            System.Single single4 = local14.solverPosition.z
		            local14.solverPosition.z = single4
		        endif
                
		        System.Int32[] children2 = this.children
		        local4 += 1
		    endwhile
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	UnityEngine.Vector3 SolveFABRIKJoint(UnityEngine.Vector3 pos1, UnityEngine.Vector3 pos2, System.Single length)
		System.Single single = pos2.z

		UnityEngine.Vector3 normalized = .normalized
		System.Single single2 = normalized.z
		length = single
		single = length
		this. = single2
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	UnityEngine.Vector3 GetDirToBendPoint(UnityEngine.Vector3 direction, UnityEngine.Vector3 bendDirection, System.Single directionMagnitude)
		System.Single local5 =  * 0.5
		  = direction.

		System.Single single = UnityEngine.Mathf.Clamp()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z
		System.Single single3 = bendDirection.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)
		    System.Single single4 = bendDirection.z

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		else

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		endif
        
		System.Single single5 = zero2.z
		this. = single5
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void SolveChildConstraints(RootMotion.FinalIK.IKSolverFullBody solver)
		RootMotion.FinalIK.FBIKChain/ChildConstraint[] childConstraints = this.childConstraints
		ulong local3 = 0

		while (local3 < childConstraints.Length)
		    RootMotion.FinalIK.FBIKChain/ChildConstraint childConstraint = childConstraints[local3]

		    childConstraint.Solve(solver) //(IKSolverFullBody solver)
		    RootMotion.FinalIK.FBIKChain/ChildConstraint[] childConstraints2 = this.childConstraints
		    local3 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void SolveLinearConstraint(RootMotion.FinalIK.IKSolver/Node node1, RootMotion.FinalIK.IKSolver/Node node2, System.Single crossFade, System.Single distance)
		System.Single single = node2.solverPosition.z

		System.Single magnitude = this.magnitude

		if (node1 != 0)

		    if (node1 != 0)
		        System.Single single2 = node1.solverPosition.z
		        local7 = crossFade
		        node1.solverPosition.z = single2
		        System.Single single3 = node2.solverPosition.z
		        crossFade = local7
		        node2.solverPosition.z = single3
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void ForwardReach(UnityEngine.Vector3 position)
		RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		System.Int32 length = nodes.Length
		System.Int32 local4 = length - 1
		RootMotion.FinalIK.IKSolver/Node node = nodes[local4]
		System.Single single = position.z
		node.solverPosition.z = single
		RootMotion.FinalIK.IKSolver/Node[] nodes2 = this.nodes
		System.Int32 length2 = nodes2.Length

		if (length2 > -1)
		    RootMotion.FinalIK.IKSolver/Node[] nodes3 = this.nodes
		    System.Int32 length3 = nodes3.Length
		    RootMotion.FinalIK.IKSolver/Node node2 = nodes3[length2]
		    length2 += 1
		    RootMotion.FinalIK.IKSolver/Node node3 = nodes3[length2]
		    System.Single single2 = node3.solverPosition.z
		    System.Single single3 = node2.solverPosition.z

		    UnityEngine.Vector3 normalized = .normalized
		    System.Single single4 = normalized.z
		    local14 = single3
		    node2.solverPosition.z = single4
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain
	System.Void BackwardReach(UnityEngine.Vector3 position)
		ulong local2 = 0
		System.Single rootLength = this.rootLength

		if (rootLength > local2)
		    RootMotion.FinalIK.IKSolver/Node[] nodes = this.nodes
		    RootMotion.FinalIK.IKSolver/Node local5 = nodes[0]

		    UnityEngine.Vector3 normalized = local5.normalized
		    System.Single single = position.z
		    position.z = single
		endif
        
		RootMotion.FinalIK.IKSolver/Node[] nodes2 = this.nodes
		RootMotion.FinalIK.IKSolver/Node local13 = nodes2[0]
		System.Single single2 = position.z
		local13.solverPosition.z = single2
		RootMotion.FinalIK.IKSolver/Node[] nodes3 = this.nodes

		while (1 < nodes3.Length)
		    System.Int32 length = nodes3.Length
		    RootMotion.FinalIK.IKSolver/Node node = nodes3[]
		    RootMotion.FinalIK.IKSolver/Node node2 = nodes3[]

		    UnityEngine.Vector3 normalized2 = node2.normalized
		    System.Single single3 = normalized2.z
		    rootLength = local20
		     += 1
		    node.solverPosition.z = single3
		    RootMotion.FinalIK.IKSolver/Node[] nodes4 = this.nodes
		endwhile
        
		return
		throw new System.IndexOutOfRangeException()


