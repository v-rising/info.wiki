Type: IKSolverFABRIKRoot


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	System.Boolean IsValid(System.String& message)
		RootMotion.FinalIK.FABRIKChain[] chains = this.chains
		ulong local3 = 0

		if (chains.Length != local3)
		    System.Int32 length = chains.Length

		    if (local3 < length)
		        RootMotion.FinalIK.FABRIKChain fABRIKChain = chains[local3]

		        System.Boolean isValid = fABRIKChain.IsValid(message) //(String& message)

		        if (isValid == False)
                    goto INSN_1837A2E93
                endif
		        local3 += 1
		    endif
            
		    RootMotion.FinalIK.FABRIKChain[] chains2 = this.chains

		    while (local3 < chains2.Length)
		        RootMotion.FinalIK.FABRIKChain[] chains3 = this.chains
		        System.Int32 length2 = chains3.Length

		        if (local3 < length2)

		            if (local3 != null)
		                RootMotion.FinalIK.FABRIKChain fABRIKChain2 = chains3[local3]
		                RootMotion.FinalIK.FABRIK fABRIK = fABRIKChain2.ik
		                RootMotion.FinalIK.FABRIKChain fABRIKChain3 = chains3[local3]
		                RootMotion.FinalIK.FABRIK fABRIK2 = fABRIKChain3.ik

		                System.Boolean boolean = UnityEngine.Object.op_Equality(fABRIK, fABRIK2) //(Object x, Object y)

		                if (boolean != False)
                            goto INSN_1837A2E37
                        endif
		            endif
                    
		            local3 += 1
		        endif
                
		        local3 += 1
		    endwhile
            
		    goto INSN_1837A2EB5
            
		    RootMotion.FinalIK.FABRIKChain[] chains4 = this.chains
		    RootMotion.FinalIK.FABRIKChain fABRIKChain4 = chains4[local3]
		    RootMotion.FinalIK.FABRIK fABRIK3 = fABRIKChain4.ik

		    System.String name = fABRIK3.name
		    ulong local22 = 0

		    System.String string = System.String.Concat(name, " is represented more than once in IKSolverFABRIKRoot chain.") //(String str0, String str1)
		    message. = string

		    INSN_1837A2E93:
		    ulong local24 = 0
		    return local24

		    INSN_1837A2EB5:

		    while (local3 < )
		          = local24.
		          = local24.
		          = local3.

		        if (local3 < local22)

		            if (local3 == null)
                        goto INSN_1837A32ED
                    endif

		            if (local3 >= )
                        goto INSN_1837A329A
                    endif
		            System.Int32 length3 = chains3.Length

		            if (local3 < length3)

		                if (local3 == null)
		                    RootMotion.FinalIK.FABRIKChain fABRIKChain5 = chains3[local3]
		                    System.Int32[] children = fABRIKChain5.children
		                    System.Int32 length4 = children.Length

		                    if (local3 < length4)

		                        if ("{il2cpp array field local27->}" == local3)
                                    goto INSN_1837A30B2
                                endif
		                        local3 += 1
		                    endwhile
                            
		                    goto INSN_1837A33CD
                            
		                    local3 += 1
		                endwhile
                        
		                goto INSN_1837A33CD
                        
		                System.Int32 length5 = chains3.Length
		                RootMotion.FinalIK.FABRIKChain fABRIKChain6 = chains3[local3]
		                System.Int32[] children2 = fABRIKChain6.children
		                System.Int32 length6 = children2.Length

		                if (local3 < length6)

		                    if (local3 != null)

		                        if ("{il2cpp array field local31->}" == local3)
                                    goto INSN_1837A3228
                                endif
		                    endif
                            
		                    local3 += 1
		                endwhile
                        
		                goto INSN_1837A33CD
                        
		                local3 += 1
		            endwhile
                    
		            goto INSN_1837A33CD
                    
		            local3 += 1

		            if (chains3 == 0)
		            endwhile
                    
		            goto INSN_1837A339F
                    

		            INSN_1837A30B2:
		            System.String[] local33 = new System.String[5]
		            local33[0] = "Circular parenting. "
		            RootMotion.FinalIK.FABRIKChain[] chains5 = this.chains
		            RootMotion.FinalIK.FABRIKChain fABRIKChain7 = chains5[local3]
		            RootMotion.FinalIK.FABRIK fABRIK4 = fABRIKChain7.ik

		            System.String name2 = fABRIK4.name
		            local33[1] = name2
		            local33[2] = " already has "
		            RootMotion.FinalIK.FABRIKChain[] chains6 = this.chains
		            RootMotion.FinalIK.FABRIKChain fABRIKChain8 = chains6[local3]
		            RootMotion.FinalIK.FABRIK fABRIK5 = fABRIKChain8.ik

		            System.String name3 = fABRIK5.name
		            local33[3] = name3
		            local33[4] = " listed as it's child."

		            System.String string2 = System.String.Concat(local33) //(String[] values)

		            INSN_1837A3228:

		            System.String string3 = .ToString()
		            RootMotion.FinalIK.FABRIKChain[] chains7 = this.chains
		            RootMotion.FinalIK.FABRIKChain fABRIKChain9 = chains7[local3]
		            RootMotion.FinalIK.FABRIK fABRIK6 = fABRIKChain9.ik

		            System.String name4 = fABRIK6.name

		            System.String string4 = System.String.Concat("Chain number ", string3, " is represented more than once in the children of ", name4) //(String str0, String str1, String str2, String str3)

		            INSN_1837A329A:
		              = local3.

		            System.String name5 = .name

		            System.String string5 = .ToString()

		            INSN_1837A32ED:
		              = local3.

		            System.String name6 = .name

		            System.String string6 = .ToString()
		              = local3.

		            System.String name7 = .name

		            System.String string7 = .ToString()

		            System.String string8 = System.String.Concat(name7, "IKSolverFABRIKRoot chain at index ", string7, " has invalid children array. Child index is < 0.") //(String str0, String str1, String str2, String str3)

		            INSN_1837A339F:
		        endif
                
		        message. = "IKSolverFABRIKRoot contains no chains."
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	System.Void StoreDefaultLocalState()
		UnityEngine.Transform root = this.root

		UnityEngine.Vector3 localPosition = .localPosition
		RootMotion.FinalIK.FABRIKChain[] chains = this.chains
		ulong local5 = 0
		System.Single single = localPosition.z
		this.rootDefaultPosition.z = single

		while (local5 < chains.Length)
		    RootMotion.FinalIK.FABRIKChain fABRIKChain = chains[local5]
		    RootMotion.FinalIK.FABRIK fABRIK = fABRIKChain.ik
		    RootMotion.FinalIK.IKSolverFABRIK solver = fABRIK.solver

		    solver.StoreDefaultLocalState()
		    RootMotion.FinalIK.FABRIKChain[] chains2 = this.chains
		    local5 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	System.Void FixTransforms()

		if ( != 0)
		    UnityEngine.Transform root = this.root
		    System.Single single = this.rootDefaultPosition.z

		    root.set_localPosition()
		    RootMotion.FinalIK.FABRIKChain[] chains = this.chains
		    ulong local5 = 0

		    while (local5 < chains.Length)
		        RootMotion.FinalIK.FABRIKChain fABRIKChain = chains[local5]
		        RootMotion.FinalIK.FABRIK fABRIK = fABRIKChain.ik
		        RootMotion.FinalIK.IKSolverFABRIK solver = fABRIK.solver

		        solver.FixTransforms()
		        RootMotion.FinalIK.FABRIKChain[] chains2 = this.chains
		        local5 += 1
		    endwhile
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	System.Void OnInitiate()
		RootMotion.FinalIK.FABRIKChain[] chains = this.chains
		ulong local2 = 0
		ulong local3 = 0

		while (local3 < chains.Length)
		    RootMotion.FinalIK.FABRIKChain fABRIKChain = chains[local2]

		    fABRIKChain.Initiate()
		    RootMotion.FinalIK.FABRIKChain[] chains2 = this.chains
		    local2 += 1
		    local3 = local2
		endwhile
        
		System.Int32 length = chains2.Length
		System.Boolean[] local8 = new System.Boolean[length]
		this.isRoot = local8
		RootMotion.FinalIK.FABRIKChain[] chains3 = this.chains
		ulong local10 = 0
		ulong local11 = 0

		if (local10 < chains3.Length)
		    System.Boolean[] isRoot = this.isRoot
		    ulong local13 = 0
		    System.Int32 length2 = chains3.Length

		    if (local13 >= length2)
                goto INSN_1837A36B7
            endif
		    ulong local15 = 0
		    System.Int32 length3 = chains3.Length
		    RootMotion.FinalIK.FABRIKChain fABRIKChain2 = chains3[local13]
		    System.Int32[] children = fABRIKChain2.children
		    System.Int32 length4 = children.Length

		    if (local15 < length4)

		        if ("{il2cpp array field local18->}" == local11)
                    goto INSN_1837A36B3
                endif
		        local15 += 1
		    endwhile
            
		    goto INSN_1837A3701
            
		    local13 += 1
		endwhile
        
		goto INSN_1837A3701
        

		INSN_1837A36B7:
		local11 += 1
		local11. = 1
		local10 = local11
		RootMotion.FinalIK.FABRIKChain[] chains4 = this.chains

		if (chains4 == 0)
		endwhile
        
		goto INSN_1837A36E7
        
		else
		return
		endif
    
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	System.Boolean IsRoot(System.Int32 index)
		RootMotion.FinalIK.FABRIKChain[] chains = this.chains
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 length = chains.Length

		while (local4 < length)
		    System.Int32 length2 = chains.Length
		    ulong local7 = 0
		    RootMotion.FinalIK.FABRIKChain fABRIKChain = chains[local3]
		    System.Int32[] children = fABRIKChain.children
		    System.Int32 length3 = children.Length

		    if (local7 < length3)

		        if ("{il2cpp array field local9->}" == index)
                    goto INSN_1837A2BB1
                endif
		        local7 += 1
		        length = length2
		    endwhile
            
		    goto INSN_1837A2BF1
            
		    local3 += 1
		    local4 = local3
		endwhile
        
		goto INSN_1837A2BBE
        
		ulong local11 = 0
		return local11

		INSN_1837A2BBE:
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	System.Void OnUpdate()
		System.Single iKPositionWeight = this.IKPositionWeight
		ulong local2 = 0

		if (this.zeroWeightApplied == False)
		    ulong local4 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(iKPositionWeight, local4, 1) //(Single value, Single min, Single max)
		    RootMotion.FinalIK.FABRIKChain[] chains = this.chains
		    ulong local7 = 0
		    ulong local8 = 0
		    this.IKPositionWeight = single

		    while (local8 < chains.Length)
		        RootMotion.FinalIK.FABRIKChain fABRIKChain = chains[local7]
		        RootMotion.FinalIK.FABRIK fABRIK = fABRIKChain.ik
		        RootMotion.FinalIK.IKSolverFABRIK solver = fABRIK.solver
		        System.Single iKPositionWeight2 = this.IKPositionWeight
		        local7 += 1
		        solver.IKPositionWeight = iKPositionWeight2
		        local8 = local7
		        RootMotion.FinalIK.FABRIKChain[] chains2 = this.chains
		    endwhile
            

		    if (local2 >= )
                goto INSN_1837A396C
            endif
		    ulong local14 = 0
		    this.zeroWeightApplied = False

		    if (this.iterations <= local14)
                goto INSN_1837A394F
            endif
		    ulong local15 = 0
		    RootMotion.FinalIK.FABRIKChain[] chains3 = this.chains
		    System.Int32 length = chains3.Length

		    if (local15 >= length)
                goto INSN_1837A38A4
            endif
		    System.Boolean[] isRoot = this.isRoot

		    if ( == 0)
                goto INSN_1837A38A0
            endif
		    RootMotion.FinalIK.FABRIKChain fABRIKChain2 = chains3[local15]

		    fABRIKChain2.Stage1(chains3) //(FABRIKChain[] chain)

		    INSN_1837A38A0:
		    local15 += 1

		    INSN_1837A38A4:

		    UnityEngine.Vector3 centroid = .GetCentroid()
		    UnityEngine.Transform root = this.root
		    System.Single single2 = centroid.z

		    root.set_position()
		    ulong local26 = 0
		    RootMotion.FinalIK.FABRIKChain[] chains4 = this.chains
		    System.Int32 length2 = chains4.Length

		    if (local26 >= length2)
                goto INSN_1837A3944
            endif
		    System.Boolean[] isRoot2 = this.isRoot

		    if ( == 0)
                goto INSN_1837A3940
            endif
		    RootMotion.FinalIK.FABRIKChain fABRIKChain3 = chains4[local26]

		    fABRIKChain3.Stage2()

		    INSN_1837A3940:
		    local26 += 1

		    INSN_1837A3944:
		    local14 += 1

		    INSN_1837A394F:
		endif
        
		return

		INSN_1837A396C:
		this.zeroWeightApplied = True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	RootMotion.FinalIK.IKSolver/Point[] GetPoints()
		ulong local1 = 0
		RootMotion.FinalIK.IKSolver/Point[] local2 = new RootMotion.FinalIK.IKSolver/Point[local1]
		RootMotion.FinalIK.FABRIKChain[] chains = this.chains
		ulong local4 = 0
		ulong local5 = 0

		while (local5 < chains.Length)
		    RootMotion.FinalIK.FABRIKChain fABRIKChain = chains[local4]
		    RootMotion.FinalIK.FABRIK fABRIK = fABRIKChain.ik
		    RootMotion.FinalIK.IKSolverFABRIK solver = fABRIK.solver

		    RootMotion.FinalIK.IKSolver/Point[] points = solver.GetPoints()
		    System.Int32 length = local2.Length

		    System.Array.Resize<RootMotion.FinalIK.IKSolver/Point>()
		    ulong local11 = 0
		    System.Int32 length2 = local2.Length

		    if (length2 < local2.Length)
		        RootMotion.FinalIK.IKSolver/Point point = points[local11]

		        if (point != 0)

		            if (local11 == 0)
                        goto INSN_1837A2AED
                    endif
		        endif
                
		        length2 += 4
		        local11 += 1
		        length2 += 1
		    endwhile
            
		    goto INSN_1837A2AE7
            
		    RootMotion.FinalIK.FABRIKChain[] chains2 = this.chains
		    local4 += 1
		    local5 = local4
		endwhile
        
		return local2

		INSN_1837A2AE7:
		throw new System.NullReferenceException()

		INSN_1837A2AED:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	RootMotion.FinalIK.IKSolver/Point GetPoint(UnityEngine.Transform transform)
		RootMotion.FinalIK.FABRIKChain[] chains = this.chains
		ulong local3 = 0

		while (local3 < chains.Length)
		    RootMotion.FinalIK.FABRIKChain fABRIKChain = chains[local3]
		    RootMotion.FinalIK.FABRIK fABRIK = fABRIKChain.ik
		    RootMotion.FinalIK.IKSolverFABRIK solver = fABRIK.solver

		    RootMotion.FinalIK.IKSolver/Point point = solver.GetPoint(transform) //(Transform transform)

		    if (point != 0)
                goto INSN_1837A28F3
            endif
		    RootMotion.FinalIK.FABRIKChain[] chains2 = this.chains
		    local3 += 1
		endwhile
        
		ulong local9 = 0

		INSN_1837A28F3:
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	System.Void AddPointsToArray(RootMotion.FinalIK.IKSolver/Point[]& array, RootMotion.FinalIK.FABRIKChain chain)
		RootMotion.FinalIK.FABRIK fABRIK = chain.ik
		RootMotion.FinalIK.IKSolverFABRIK solver = fABRIK.solver

		RootMotion.FinalIK.IKSolver/Point[] points = solver.GetPoints()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Array.Resize<RootMotion.FinalIK.IKSolver/Point>()
		ulong local6 = 0
		//UNKNOWN CLASS OFFSET READ HERE
		RootMotion.FinalIK.IKSolver/Point point = points[local6]

		if (point != 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (local6 == 0)
                goto INSN_1837A239A
            endif
		endif
        
		local6 += 4
		array. = point
		local6 += 1
		 += 1
		endwhile
    
		return
		throw new System.NullReferenceException()

		INSN_1837A239A:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	UnityEngine.Vector3 GetCentroid()

		UnityEngine.Vector3 position = this.position
		System.Single single = position.z
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		  = single.

		while (local4 < )

		    if ( != local4)
		    endif
            
		    local4 += 1
		endwhile
        

		if (local4 < )

		    if ( != 0)

		        if (local6 > local5)
		              = single.
		              = single.
		              = single.
		              = single.
		              = single.

		            UnityEngine.Vector3 position2 = single.position
		            System.Single single2 = position2.z
		              = single.

		            System.Single single3 = UnityEngine.Mathf.Clamp(local6, 1, local6) //(Single value, Single min, Single max)
		        endif
                
		        local4 += 1

		        if (single == 0)
		        endwhile
                
		        goto INSN_1837A2731
                
		    else

		        UnityEngine.Vector3 position3 = single.position
		        System.Single single4 = position3.z

		        System.Single single5 = UnityEngine.Mathf.Clamp01(single) //(Single value)
		        this. = single4
		        return this
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverFABRIKRoot
	System.Void .ctor()
		this.iterations = 4
		ulong local1 = 0
		RootMotion.FinalIK.FABRIKChain[] local2 = new RootMotion.FinalIK.FABRIKChain[local1]
		this.chains = local2

		base..ctor()
		return


