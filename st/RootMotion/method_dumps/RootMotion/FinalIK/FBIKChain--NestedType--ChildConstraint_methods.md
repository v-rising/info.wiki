Type: ChildConstraint


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain/ChildConstraint
	System.Single get_nominalDistance()
		System.Single nominalDistance = this.<nominalDistance>k__BackingField
		return nominalDistance



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain/ChildConstraint
	System.Void set_nominalDistance(System.Single value)
		this.<nominalDistance>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain/ChildConstraint
	System.Boolean get_isRigid()
		System.Boolean isRigid = this.<isRigid>k__BackingField
		return isRigid



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain/ChildConstraint
	System.Void set_isRigid(System.Boolean value)
		this.<isRigid>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain/ChildConstraint
	System.Void .ctor(UnityEngine.Transform bone1, UnityEngine.Transform bone2, System.Single pushElasticity, System.Single pullElasticity)

		base..ctor()
		this.bone1 = bone1
		this.bone2 = bone2
		this.pushElasticity = pushElasticity
		this.pullElasticity = 0
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain/ChildConstraint
	System.Void Initiate(RootMotion.FinalIK.IKSolverFullBody solver)
		UnityEngine.Transform bone1 = this.bone1

		System.Int32 chainIndex = solver.GetChainIndex(bone1) //(Transform transform)
		UnityEngine.Transform bone2 = this.bone2
		this.chain1Index = chainIndex

		System.Int32 chainIndex2 = solver.GetChainIndex(bone2) //(Transform transform)
		this.chain2Index = chainIndex2

		this.OnPreSolve(solver) //(IKSolverFullBody solver)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain/ChildConstraint
	System.Void OnPreSolve(RootMotion.FinalIK.IKSolverFullBody solver)
		RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		System.Int32 chain1Index = this.chain1Index
		RootMotion.FinalIK.FBIKChain fBIKChain = chain[chain1Index]
		RootMotion.FinalIK.IKSolver/Node[] nodes = fBIKChain.nodes
		RootMotion.FinalIK.IKSolver/Node local6 = nodes[0]
		UnityEngine.Transform transform = local6.transform

		UnityEngine.Vector3 position = .position
		RootMotion.FinalIK.FBIKChain[] chain2 = solver.chain
		System.Single single = position.z
		System.Int32 chain2Index = this.chain2Index
		RootMotion.FinalIK.FBIKChain fBIKChain2 = chain2[chain2Index]
		RootMotion.FinalIK.IKSolver/Node[] nodes2 = fBIKChain2.nodes
		RootMotion.FinalIK.IKSolver/Node local15 = nodes2[0]
		UnityEngine.Transform transform2 = local15.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z

		System.Single single3 = UnityEngine.Vector3.Distance()
		this.<nominalDistance>k__BackingField = single3
		ulong local22 = 0
		ulong local23 = 0

		if (local22 < this.pushElasticity)
		else
		endif
        
		this.<isRigid>k__BackingField = local23

		if (local23 != 0)
            goto INSN_1839ED6AA
        endif

		INSN_1839ED6AA:
		RootMotion.FinalIK.FBIKChain[] chain3 = solver.chain
		System.Int32 chain1Index2 = this.chain1Index
		System.Int32 length = chain3.Length
		RootMotion.FinalIK.FBIKChain fBIKChain3 = chain3[chain1Index2]
		System.Single pull = fBIKChain3.pull
		System.Int32 chain2Index2 = this.chain2Index
		RootMotion.FinalIK.FBIKChain fBIKChain4 = chain3[chain2Index2]
		System.Single local32 = pull * 0.5
		this.crossFade = constant18
		this.inverseCrossFade = constant18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FBIKChain/ChildConstraint
	System.Void Solve(RootMotion.FinalIK.IKSolverFullBody solver)
		System.Single pushElasticity = this.pushElasticity
		ulong local3 = 0
		System.Single pullElasticity = this.pullElasticity

		if (pullElasticity < 1)
		    RootMotion.FinalIK.FBIKChain[] chain = solver.chain
		    System.Int32 chain2Index = this.chain2Index
		    System.Int32 length = chain.Length
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain[chain2Index]
		    RootMotion.FinalIK.IKSolver/Node[] nodes = fBIKChain.nodes
		    RootMotion.FinalIK.IKSolver/Node local10 = nodes[0]
		    System.Int32 chain1Index = this.chain1Index
		    RootMotion.FinalIK.FBIKChain fBIKChain2 = chain[chain1Index]
		    RootMotion.FinalIK.IKSolver/Node[] nodes2 = fBIKChain2.nodes
		    RootMotion.FinalIK.IKSolver/Node local14 = nodes2[0]
		    System.Single single = local10.solverPosition.y

		    System.Single magnitude = local14.magnitude
		    System.Single nominalDistance = this.<nominalDistance>k__BackingField
		    single = magnitude

		    if (local14 != 0)

		        if (local14 != 0)

		            if (this.<isRigid>k__BackingField == False)

		                if (single > nominalDistance)
		                else
		                endif
                        
		            endif
                    
		            RootMotion.FinalIK.FBIKChain[] chain2 = solver.chain
		            System.Int32 chain1Index2 = this.chain1Index
		            RootMotion.FinalIK.FBIKChain fBIKChain3 = chain2[chain1Index2]
		            RootMotion.FinalIK.IKSolver/Node[] nodes3 = fBIKChain3.nodes
		            RootMotion.FinalIK.IKSolver/Node local28 = nodes3[0]
		            single = local29
		            System.Single single2 = local28.solverPosition.z
		            local28.solverPosition.z = single2
		            RootMotion.FinalIK.FBIKChain[] chain3 = solver.chain
		            System.Int32 chain2Index2 = this.chain2Index
		            RootMotion.FinalIK.FBIKChain fBIKChain4 = chain3[chain2Index2]
		            RootMotion.FinalIK.IKSolver/Node[] nodes4 = fBIKChain4.nodes
		            RootMotion.FinalIK.IKSolver/Node local35 = nodes4[0]
		            System.Single single3 = local35.solverPosition.z
		            nominalDistance = single
		            local35.solverPosition.z = single3
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()


