Type: IKSolverFullBody


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	RootMotion.FinalIK.IKEffector GetEffector(UnityEngine.Transform t)
		RootMotion.FinalIK.IKEffector[] effectors = this.effectors
		ulong local3 = 0

		while (local3 < effectors.Length)
		    RootMotion.FinalIK.IKEffector iKEffector = effectors[local3]
		    UnityEngine.Transform bone = iKEffector.bone

		    System.Boolean boolean = UnityEngine.Object.op_Equality(bone, t) //(Object x, Object y)
		    RootMotion.FinalIK.IKEffector[] effectors2 = this.effectors

		    if (boolean == False)
		        local3 += 1
		    endwhile
            
		    goto INSN_184F673CB
            
		    RootMotion.FinalIK.IKEffector iKEffector2 = effectors2[local3]
		    return iKEffector2

		    INSN_184F673CB:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	RootMotion.FinalIK.FBIKChain GetChain(UnityEngine.Transform transform)

		System.Int32 chainIndex = this.GetChainIndex(transform) //(Transform transform)

		if (chainIndex != -1)
		    RootMotion.FinalIK.FBIKChain[] chain = this.chain
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain[chainIndex]
		    return fBIKChain
		endif
        
		ulong local6 = 0
		return local6
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Int32 GetChainIndex(UnityEngine.Transform transform)
		RootMotion.FinalIK.FBIKChain[] chain = this.chain
		ulong local3 = 0
		ulong local4 = 0

		while (local4 < chain.Length)
		    ulong local5 = 0
		    RootMotion.FinalIK.FBIKChain[] chain2 = this.chain
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain2[local3]
		    RootMotion.FinalIK.IKSolver/Node[] nodes = fBIKChain.nodes
		    System.Int32 length = nodes.Length

		    if (local5 < length)
		        RootMotion.FinalIK.IKSolver/Node node = nodes[local5]
		        UnityEngine.Transform transform = node.transform

		        System.Boolean boolean = UnityEngine.Object.op_Equality(transform, transform) //(Object x, Object y)

		        if (boolean != False)
                    goto INSN_184F67238
                endif
		        local5 += 1
		    endif
            
		    local3 += 1
		    local4 = local3
		endwhile
        
		goto INSN_184F67255
        
		return local3

		INSN_184F67255:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	RootMotion.FinalIK.IKSolver/Node GetNode(System.Int32 chainIndex, System.Int32 nodeIndex)
		RootMotion.FinalIK.FBIKChain[] chain = this.chain
		RootMotion.FinalIK.FBIKChain fBIKChain = chain[chainIndex]
		RootMotion.FinalIK.IKSolver/Node[] nodes = fBIKChain.nodes
		chainIndex = nodeIndex
		RootMotion.FinalIK.IKSolver/Node node = nodes[chainIndex]
		return node
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void GetChainAndNodeIndexes(UnityEngine.Transform transform, System.Int32& chainIndex, System.Int32& nodeIndex)

		System.Int32 chainIndex = this.GetChainIndex(transform) //(Transform transform)
		chainIndex.m_value = chainIndex

		if (chainIndex != -1)
		    RootMotion.FinalIK.FBIKChain[] chain = this.chain
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain[chainIndex]

		    System.Int32 nodeIndex = fBIKChain.GetNodeIndex(transform) //(Transform boneTransform)
		    nodeIndex.m_value = nodeIndex
		else
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	RootMotion.FinalIK.IKSolver/Point[] GetPoints()
		RootMotion.FinalIK.FBIKChain[] chain = this.chain
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 length = chain.Length

		while (local4 < length)
		    local4 = local3
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain[local3]
		    RootMotion.FinalIK.IKSolver/Node[] nodes = fBIKChain.nodes
		    local3 += 1
		    local4 = local3
		endwhile
        
		RootMotion.FinalIK.IKSolver/Point[] local8 = new RootMotion.FinalIK.IKSolver/Point[local2]
		RootMotion.FinalIK.FBIKChain[] chain2 = this.chain
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0

		while (local10 < chain2.Length)
		    ulong local13 = 0
		    RootMotion.FinalIK.FBIKChain[] chain3 = this.chain
		    RootMotion.FinalIK.FBIKChain fBIKChain2 = chain3[local12]
		    RootMotion.FinalIK.IKSolver/Node[] nodes2 = fBIKChain2.nodes
		    System.Int32 length2 = nodes2.Length

		    if (local13 < length2)
		        RootMotion.FinalIK.IKSolver/Node node = nodes2[local13]
		        local10 = local11
		        throw new System.IndexOutOfRangeException()
		        local11 += 1
		        local13 += 1
		    endif
            
		    local12 += 1
		    local10 = local12
		endwhile
        
		return local8
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	RootMotion.FinalIK.IKSolver/Point GetPoint(UnityEngine.Transform transform)
		RootMotion.FinalIK.FBIKChain[] chain = this.chain
		ulong local3 = 0
		ulong local4 = 0

		while (local4 < chain.Length)
		    ulong local5 = 0
		    RootMotion.FinalIK.FBIKChain[] chain2 = this.chain
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain2[local3]
		    RootMotion.FinalIK.IKSolver/Node[] nodes = fBIKChain.nodes
		    System.Int32 length = nodes.Length

		    if (local5 < length)
		        RootMotion.FinalIK.IKSolver/Node node = nodes[local5]
		        UnityEngine.Transform transform = node.transform

		        System.Boolean boolean = UnityEngine.Object.op_Equality(transform, transform) //(Object x, Object y)

		        if (boolean != False)
                    goto INSN_184F6758C
                endif
		        local5 += 1
		    endif
            
		    local3 += 1
		    local4 = local3
		endwhile
        
		goto INSN_184F675D8
        
		RootMotion.FinalIK.FBIKChain[] chain3 = this.chain
		RootMotion.FinalIK.FBIKChain fBIKChain2 = chain3[local3]
		RootMotion.FinalIK.IKSolver/Node[] nodes2 = fBIKChain2.nodes
		RootMotion.FinalIK.IKSolver/Node node2 = nodes2[local5]
		return node2

		INSN_184F675D8:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Boolean IsValid(System.String& message)
		RootMotion.FinalIK.FBIKChain[] chain = this.chain

		if (chain != 0)

		    if (chain.Length != 0)
		        ulong local3 = 0

		        while (local3 < chain.Length)
		            RootMotion.FinalIK.FBIKChain fBIKChain = chain[local3]

		            System.Boolean isValid = fBIKChain.IsValid(message) //(String& message)

		            if (isValid == False)
                        goto INSN_184F679DD
                    endif
		            RootMotion.FinalIK.FBIKChain[] chain2 = this.chain
		            local3 += 1
		        endwhile
                
		        RootMotion.FinalIK.IKEffector[] effectors = this.effectors
		        System.Int32 length = effectors.Length

		        if (local3 >= length)
                    goto INSN_184F678EE
                endif
		        RootMotion.FinalIK.IKEffector iKEffector = effectors[local3]

		        System.Boolean isValid2 = iKEffector.IsValid(this, message) //(IKSolver solver, String& message)

		        if (isValid2 == False)
                    goto INSN_184F679DD
                endif
		        local3 += 1

		        INSN_184F678EE:
		        RootMotion.FinalIK.IKMappingSpine spineMapping = this.spineMapping

		        System.Boolean isValid3 = spineMapping.IsValid(this, message) //(IKSolver solver, String& message)

		        if (isValid3 == False)
                    goto INSN_184F679DD
                endif
		        RootMotion.FinalIK.IKMappingLimb[] limbMappings = this.limbMappings
		        System.Int32 length2 = limbMappings.Length

		        if (local3 >= length2)
                    goto INSN_184F67970
                endif
		        RootMotion.FinalIK.IKMappingLimb iKMappingLimb = limbMappings[local3]

		        System.Boolean isValid4 = iKMappingLimb.IsValid(this, message) //(IKSolver solver, String& message)

		        if (isValid4 == False)
                    goto INSN_184F679DD
                endif
		        local3 += 1

		        INSN_184F67970:
		        RootMotion.FinalIK.IKMappingBone[] boneMappings = this.boneMappings
		        System.Int32 length3 = boneMappings.Length

		        if (local3 >= length3)
                    goto INSN_184F679C0
                endif
		        RootMotion.FinalIK.IKMappingBone iKMappingBone = boneMappings[local3]

		        System.Boolean isValid5 = iKMappingBone.IsValid(this, message) //(IKSolver solver, String& message)

		        if (isValid5 == False)
                    goto INSN_184F679DD
                endif
		        local3 += 1

		        INSN_184F679C0:
		        return True

		        INSN_184F679DD:
		    endif
            
		    message. = "FBIK chain length is 0, can't initiate solver."
		    ulong local24 = 0
		    return local24
		endif
        
		message. = "FBIK chain is null, can't initiate solver."
		ulong local25 = 0
		return local25
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void StoreDefaultLocalState()
		RootMotion.FinalIK.IKMappingSpine spineMapping = this.spineMapping

		spineMapping.StoreDefaultLocalState()
		RootMotion.FinalIK.IKMappingLimb[] limbMappings = this.limbMappings
		ulong local4 = 0

		while (local4 < limbMappings.Length)
		    RootMotion.FinalIK.IKMappingLimb iKMappingLimb = limbMappings[local4]

		    iKMappingLimb.StoreDefaultLocalState()
		    RootMotion.FinalIK.IKMappingLimb[] limbMappings2 = this.limbMappings
		    local4 += 1
		endwhile
        
		RootMotion.FinalIK.IKMappingBone[] boneMappings = this.boneMappings

		if (local4 < boneMappings.Length)
		    RootMotion.FinalIK.IKMappingBone iKMappingBone = boneMappings[local4]

		    iKMappingBone.StoreDefaultLocalState()
		    RootMotion.FinalIK.IKMappingBone[] boneMappings2 = this.boneMappings
		    local4 += 1

		    if (boneMappings2 == 0)
		    endwhile
            
		    goto INSN_184F686C7
            
		else
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onStoreDefaultLocalState = this.OnStoreDefaultLocalState

		    if (onStoreDefaultLocalState != 0)

		        onStoreDefaultLocalState.Invoke()
		    endif
            
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void FixTransforms()

		if ( != 0)
		    ulong local1 = 0

		    if (local1 < )
		        RootMotion.FinalIK.IKMappingSpine spineMapping = this.spineMapping

		        spineMapping.FixTransforms()
		        RootMotion.FinalIK.IKMappingLimb[] limbMappings = this.limbMappings
		        ulong local5 = 0

		        while (local5 < limbMappings.Length)
		            RootMotion.FinalIK.IKMappingLimb iKMappingLimb = limbMappings[local5]

		            iKMappingLimb.FixTransforms()
		            RootMotion.FinalIK.IKMappingLimb[] limbMappings2 = this.limbMappings
		            local5 += 1
		        endwhile
                
		        RootMotion.FinalIK.IKMappingBone[] boneMappings = this.boneMappings

		        if (local5 < boneMappings.Length)
		            RootMotion.FinalIK.IKMappingBone iKMappingBone = boneMappings[local5]

		            iKMappingBone.FixTransforms()
		            RootMotion.FinalIK.IKMappingBone[] boneMappings2 = this.boneMappings
		            local5 += 1

		            if (boneMappings2 == 0)
		            endwhile
                    
		            goto INSN_184F67045
                    
		        else
		            RootMotion.FinalIK.IKSolver/UpdateDelegate onFixTransforms = this.OnFixTransforms

		            if (onFixTransforms != 0)

		                onFixTransforms.Invoke()
		            endif
                    
		        endif
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void OnInitiate()
		ulong local1 = 0
		RootMotion.FinalIK.FBIKChain[] chain = this.chain

		while (local1 < chain.Length)
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain[local1]

		    fBIKChain.Initiate(this) //(IKSolverFullBody solver)
		    RootMotion.FinalIK.FBIKChain[] chain2 = this.chain
		    local1 += 1
		endwhile
        
		RootMotion.FinalIK.IKEffector[] effectors = this.effectors
		System.Int32 length = effectors.Length

		if (local1 >= length)
            goto INSN_184F67B41
        endif
		RootMotion.FinalIK.IKEffector iKEffector = effectors[local1]

		iKEffector.Initiate(this) //(IKSolverFullBody solver)
		local1 += 1

		INSN_184F67B41:
		RootMotion.FinalIK.IKMappingSpine spineMapping = this.spineMapping

		spineMapping.Initiate(this) //(IKSolverFullBody solver)
		RootMotion.FinalIK.IKMappingBone[] boneMappings = this.boneMappings
		System.Int32 length2 = boneMappings.Length

		if (local1 >= length2)
            goto INSN_184F67BA7
        endif
		RootMotion.FinalIK.IKMappingBone iKMappingBone = boneMappings[local1]

		iKMappingBone.Initiate(this) //(IKSolverFullBody solver)
		local1 += 1

		INSN_184F67BA7:
		RootMotion.FinalIK.IKMappingLimb[] limbMappings = this.limbMappings
		System.Int32 length3 = limbMappings.Length

		if (local1 >= length3)
            goto INSN_184F67BE6
        endif
		RootMotion.FinalIK.IKMappingLimb iKMappingLimb = limbMappings[local1]

		iKMappingLimb.Initiate(this) //(IKSolverFullBody solver)
		local1 += 1

		INSN_184F67BE6:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void OnUpdate()
		System.Single iKPositionWeight = this.IKPositionWeight
		ulong local2 = 0

		if (local2 < iKPositionWeight)
		    RootMotion.FinalIK.FBIKChain[] chain = this.chain

		    if (chain.Length == 0)
                goto INSN_184F67DC9
            endif

		    System.Single single = UnityEngine.Mathf.Clamp(iKPositionWeight, local2, 1) //(Single value, Single min, Single max)
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreRead = this.OnPreRead
		    this.IKPositionWeight = single

		    if (onPreRead != 0)

		        onPreRead.Invoke()
		    endif
            

		    this.ReadPose()
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreSolve = this.OnPreSolve

		    if (onPreSolve == 0)
                goto INSN_184F67CD9
            endif

		    onPreSolve.Invoke()

		    INSN_184F67CD9:

		    this.Solve()
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPostSolve = this.OnPostSolve

		    if (onPostSolve == 0)
                goto INSN_184F67CFF
            endif

		    onPostSolve.Invoke()

		    INSN_184F67CFF:

		    this.WritePose()
		    RootMotion.FinalIK.IKEffector[] effectors = this.effectors
		    ulong local13 = 0

		    if (local13 < effectors.Length)
		        RootMotion.FinalIK.IKEffector iKEffector = effectors[local13]

		        iKEffector.OnPostWrite()
		        RootMotion.FinalIK.IKEffector[] effectors2 = this.effectors
		        local13 += 1
		    endwhile
            
		    goto INSN_184F67DC9
            
		    RootMotion.FinalIK.IKEffector local17 = effectors2[9]
		    ulong local18 = 0

		    if (local18 < local17.target)

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        local18 += 1
		        RootMotion.FinalIK.IKEffector[] effectors3 = this.effectors

		        if (effectors3 == 0)
		        endwhile
                
		        goto INSN_184F67DC9
                
		    else
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void ReadPose()
		RootMotion.FinalIK.FBIKChain[] chain = this.chain
		ulong local2 = 0

		while (local2 < chain.Length)
		    RootMotion.FinalIK.FBIKChain fBIKChain = chain[local2]
		    RootMotion.FinalIK.IKConstraintBend bendConstraint = fBIKChain.bendConstraint

		    if (bendConstraint.<initiated>k__BackingField != local2)
		        RootMotion.FinalIK.IKSolver/Node[] nodes = fBIKChain.nodes
		        System.Single iKPositionWeight = this.IKPositionWeight
		        RootMotion.FinalIK.IKSolver/Node local7 = nodes[2]
		        UnityEngine.Transform transform = local7.transform

		        RootMotion.FinalIK.IKEffector effector = this.GetEffector(transform) //(Transform t)
		        System.Single positionWeight = effector.positionWeight

		        bendConstraint.LimitBend(iKPositionWeight, positionWeight) //(Single solverWeight, Single positionWeight)
		    endif
            
		    local2 += 1
		endwhile
        
		RootMotion.FinalIK.IKEffector[] effectors = this.effectors

		if (local2 < effectors.Length)
		    RootMotion.FinalIK.IKEffector iKEffector = effectors[local2]

		    iKEffector.ResetOffset(this) //(IKSolverFullBody solver)
		    RootMotion.FinalIK.IKEffector[] effectors2 = this.effectors
		    local2 += 1

		    if (effectors2 == 0)
		    endwhile
            
		    goto INSN_184F67F58
            
		else

		    if (local2 < effectors.Length)
		        RootMotion.FinalIK.IKEffector iKEffector2 = effectors[local2]

		        iKEffector2.OnPreSolve(this) //(IKSolverFullBody solver)
		        RootMotion.FinalIK.IKEffector[] effectors3 = this.effectors
		        local2 += 1

		        if (effectors3 == 0)
		        endwhile
                
		        goto INSN_184F67FB0
                
		    else
		        RootMotion.FinalIK.FBIKChain[] chain2 = this.chain

		        if (local2 < chain2.Length)
		            RootMotion.FinalIK.FBIKChain fBIKChain2 = chain2[local2]
		            System.Boolean local23 = this.iterations > local2

		            fBIKChain2.ReadPose(this, local23) //(IKSolverFullBody solver, Boolean fullBody)
		            RootMotion.FinalIK.FBIKChain[] chain3 = this.chain
		            local2 += 1

		            if (chain3 == 0)
		            endwhile
                    
		            goto INSN_184F68013
                    
		        else

		            if (this.iterations > local2)
		                RootMotion.FinalIK.IKMappingSpine spineMapping = this.spineMapping

		                spineMapping.ReadPose()
		                RootMotion.FinalIK.IKMappingBone[] boneMappings = this.boneMappings

		                if (local2 < boneMappings.Length)
		                    RootMotion.FinalIK.IKMappingBone iKMappingBone = boneMappings[local2]

		                    iKMappingBone.ReadPose()
		                    RootMotion.FinalIK.IKMappingBone[] boneMappings2 = this.boneMappings
		                    local2 += 1

		                    if (boneMappings2 == 0)
		                    endwhile
                            
		                    goto INSN_184F68081
                            
		                else
		                    RootMotion.FinalIK.IKMappingLimb[] limbMappings = this.limbMappings

		                    if (local2 < limbMappings.Length)
		                        RootMotion.FinalIK.IKMappingLimb iKMappingLimb = limbMappings[local2]

		                        iKMappingLimb.ReadPose()
		                        RootMotion.FinalIK.IKMappingLimb[] limbMappings2 = this.limbMappings
		                        local2 += 1

		                        if (limbMappings2 == 0)
		                        endwhile
                                
		                        goto INSN_184F680CE
                                
		                    else
		                        return
		                    endif
                            
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void Solve()
		ulong local1 = 0

		if (this.iterations > local1)

		    if (this.FABRIKPass != local1)
		    else
		    endif
            

		    if (local1 >= 1)
                goto INSN_184F68480
            endif
		    RootMotion.FinalIK.IKSolver/IterationDelegate onPreIteration = this.OnPreIteration

		    if (onPreIteration == 0)
                goto INSN_184F681B5
            endif

		    onPreIteration.Invoke(local1) //(Int32 i)

		    INSN_184F681B5:
		    RootMotion.FinalIK.IKEffector[] effectors = this.effectors
		    System.Int32 length = effectors.Length

		    if (local1 >= length)
                goto INSN_184F68229
            endif
		    RootMotion.FinalIK.IKEffector iKEffector = effectors[local1]

		    if (iKEffector.<isEndEffector>k__BackingField == local1)
                goto INSN_184F68225
            endif

		    iKEffector.Update(this) //(IKSolverFullBody solver)

		    INSN_184F68225:
		    local1 += 1

		    INSN_184F68229:

		    if (this.FABRIKPass == local1)
                goto INSN_184F6830B
            endif
		    RootMotion.FinalIK.FBIKChain[] chain = this.chain
		    RootMotion.FinalIK.FBIKChain local10 = chain[0]

		    UnityEngine.Vector3 vector3 = .Push()

		    if (this.FABRIKPass == local1)
                goto INSN_184F682A0
            endif
		    RootMotion.FinalIK.FBIKChain[] chain2 = this.chain
		    RootMotion.FinalIK.FBIKChain local14 = chain2[0]

		    local14.Reach(this) //(IKSolverFullBody solver)

		    INSN_184F682A0:
		    RootMotion.FinalIK.IKEffector[] effectors2 = this.effectors
		    System.Int32 length2 = effectors2.Length

		    if (local1 >= length2)
                goto INSN_184F6830B
            endif
		    RootMotion.FinalIK.IKEffector iKEffector2 = effectors2[local1]

		    if (iKEffector2.<isEndEffector>k__BackingField != local1)
                goto INSN_184F68307
            endif

		    iKEffector2.Update(this) //(IKSolverFullBody solver)

		    INSN_184F68307:
		    local1 += 1

		    INSN_184F6830B:
		    RootMotion.FinalIK.FBIKChain[] chain3 = this.chain
		    RootMotion.FinalIK.FBIKChain local21 = chain3[0]
		    ulong local23 = 0

		    local21.SolveTrigonometric(this, local23) //(IKSolverFullBody solver, Boolean calculateBendDirection)

		    if (this.FABRIKPass == local1)
                goto INSN_184F68463
            endif
		    RootMotion.FinalIK.FBIKChain[] chain4 = this.chain
		    RootMotion.FinalIK.FBIKChain local25 = chain4[0]

		    local25.Stage1(this) //(IKSolverFullBody solver)
		    RootMotion.FinalIK.IKEffector[] effectors3 = this.effectors
		    System.Int32 length3 = effectors3.Length

		    if (local1 >= length3)
                goto INSN_184F683E9
            endif
		    RootMotion.FinalIK.IKEffector iKEffector3 = effectors3[local1]

		    if (iKEffector3.<isEndEffector>k__BackingField != local1)
                goto INSN_184F683E5
            endif

		    iKEffector3.Update(this) //(IKSolverFullBody solver)

		    INSN_184F683E5:
		    local1 += 1

		    INSN_184F683E9:
		    RootMotion.FinalIK.FBIKChain[] chain5 = this.chain
		    RootMotion.FinalIK.FBIKChain local32 = chain5[0]
		    RootMotion.FinalIK.IKSolver/Node[] nodes = local32.nodes
		    RootMotion.FinalIK.IKSolver/Node local34 = nodes[0]
		    System.Single single = local34.solverPosition.z

		    local32.Stage2()

		    INSN_184F68463:
		    RootMotion.FinalIK.IKSolver/IterationDelegate onPostIteration = this.OnPostIteration

		    if (onPostIteration == 0)
                goto INSN_184F68479
            endif

		    onPostIteration.Invoke(local1) //(Int32 i)

		    INSN_184F68479:
		    local1 += 1
		endwhile
        
		goto INSN_184F68192
        
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreBend = this.OnPreBend

		if (onPreBend == 0)
            goto INSN_184F68493
        endif

		onPreBend.Invoke()

		INSN_184F68493:
		RootMotion.FinalIK.IKEffector[] effectors4 = this.effectors

		while (local1 < effectors4.Length)
		    RootMotion.FinalIK.IKEffector iKEffector4 = effectors4[local1]

		    if (iKEffector4.<isEndEffector>k__BackingField != False)

		        iKEffector4.Update(this) //(IKSolverFullBody solver)
		    endif
            
		    local1 += 1
		endwhile
        

		System.Int32 version = base.GetVersion()
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void ApplyBendConstraints()
		RootMotion.FinalIK.FBIKChain[] chain = this.chain
		RootMotion.FinalIK.FBIKChain local2 = chain[0]

		local2.SolveTrigonometric(this, True) //(IKSolverFullBody solver, Boolean calculateBendDirection)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void WritePose()
		ulong local1 = 0

		if (local1 < )
		    ulong local2 = 0

		    if (this.iterations > local2)
		        RootMotion.FinalIK.IKMappingSpine spineMapping = this.spineMapping

		        spineMapping.WritePose(this) //(IKSolverFullBody solver)
		        RootMotion.FinalIK.IKMappingBone[] boneMappings = this.boneMappings

		        while (local2 < boneMappings.Length)
		            RootMotion.FinalIK.IKMappingBone iKMappingBone = boneMappings[local2]
		            System.Single iKPositionWeight = this.IKPositionWeight

		            iKMappingBone.WritePose(iKPositionWeight) //(Single solverWeight)
		            RootMotion.FinalIK.IKMappingBone[] boneMappings2 = this.boneMappings
		            local2 += 1
		        endwhile
                
		        RootMotion.FinalIK.IKMappingLimb[] limbMappings = this.limbMappings

		        if (local2 < limbMappings.Length)
		            RootMotion.FinalIK.IKMappingLimb iKMappingLimb = limbMappings[local2]
		            System.Boolean local12 = this.iterations > 0

		            iKMappingLimb.WritePose(this, local12) //(IKSolverFullBody solver, Boolean fullBody)
		            RootMotion.FinalIK.IKMappingLimb[] limbMappings2 = this.limbMappings
		            local2 += 1

		            if (limbMappings2 == 0)
		            endwhile
                    
		            goto INSN_184F68804
                    
		        else
		        endif
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFullBody
	System.Void .ctor()
		this.iterations = 4
		ulong local1 = 0
		RootMotion.FinalIK.FBIKChain[] local2 = new RootMotion.FinalIK.FBIKChain[local1]
		this.chain = local2
		ulong local3 = 0
		RootMotion.FinalIK.IKEffector[] local4 = new RootMotion.FinalIK.IKEffector[local3]
		this.effectors = local4
		RootMotion.FinalIK.IKMappingSpine iKMappingSpine = new RootMotion.FinalIK.IKMappingSpine()

		iKMappingSpine..ctor()
		this.spineMapping = iKMappingSpine
		ulong local7 = 0
		RootMotion.FinalIK.IKMappingBone[] local8 = new RootMotion.FinalIK.IKMappingBone[local7]
		this.boneMappings = local8
		ulong local9 = 0
		RootMotion.FinalIK.IKMappingLimb[] local10 = new RootMotion.FinalIK.IKMappingLimb[local9]
		this.limbMappings = local10
		this.FABRIKPass = True

		base..ctor()
		return


