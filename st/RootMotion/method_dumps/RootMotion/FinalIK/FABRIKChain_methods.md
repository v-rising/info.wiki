Type: FABRIKChain


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FABRIKChain
	System.Boolean IsValid(System.String& message)
		RootMotion.FinalIK.FABRIK fABRIK = this.ik
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(fABRIK, local4) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.FABRIK fABRIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFABRIK solver = fABRIK2.solver

		    System.Boolean isValid = solver.IsValid(message) //(String& message)
		    System.Boolean local9 = isValid != False
		    return local9
		endif
        
		message. = "IK unassigned in FABRIKChain."
		ulong local10 = 0
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FABRIKChain
	System.Void Initiate()
		RootMotion.FinalIK.FABRIK fABRIK = this.ik
		ulong local3 = 0

		fABRIK.enabled = local3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FABRIKChain
	System.Void Stage1(RootMotion.FinalIK.FABRIKChain[] chain)
		System.Int32[] children = this.children
		ulong local3 = 0

		while (local3 < children.Length)
		    System.Int32 int32 = children[local3]
		    RootMotion.FinalIK.FABRIKChain fABRIKChain = chain[int32]

		    fABRIKChain.Stage1(chain) //(FABRIKChain[] chain)
		    System.Int32[] children2 = this.children
		    local3 += 1
		endwhile
        
		RootMotion.FinalIK.FABRIK fABRIK = this.ik

		if (children2.Length == 0)
            goto INSN_183A4B558
        endif
		RootMotion.FinalIK.IKSolverFABRIK solver = fABRIK.solver

		UnityEngine.Vector3 centroid = .GetCentroid()

		INSN_183A4B558:
		  = centroid.

		UnityEngine.Vector3 iKPosition = .GetIKPosition()
		System.Single single = iKPosition.z

		solver.SolveForward()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FABRIKChain
	System.Void Stage2(UnityEngine.Vector3 rootPosition, RootMotion.FinalIK.FABRIKChain[] chain)
		RootMotion.FinalIK.FABRIK fABRIK = this.ik
		RootMotion.FinalIK.IKSolverFABRIK solver = fABRIK.solver
		System.Single single = rootPosition.z

		solver.SolveBackward()
		System.Int32[] children = this.children
		ulong local8 = 0

		while (local8 < children.Length)
		    System.Int32 int32 = children[local8]
		    RootMotion.FinalIK.FABRIK fABRIK2 = this.ik
		    RootMotion.FinalIK.FABRIKChain fABRIKChain = chain[int32]
		    RootMotion.FinalIK.IKSolverFABRIK solver2 = fABRIK2.solver
		    RootMotion.FinalIK.IKSolver/Bone[] bones = solver2.bones
		    System.Int32 length = bones.Length
		    System.Int32 local15 = length - 1
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[local15]
		    UnityEngine.Transform transform = bone.transform

		    UnityEngine.Vector3 position = .position
		    System.Single single2 = position.z

		    fABRIKChain.Stage2()
		    System.Int32[] children2 = this.children
		    local8 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FABRIKChain
	UnityEngine.Vector3 GetCentroid(RootMotion.FinalIK.FABRIKChain[] chain)
		RootMotion.FinalIK.FABRIKChain local2 = chain[3]

		[instruction error - managed method being called is null]
		RootMotion.FinalIK.FABRIKChain local3 = chain[0]
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Single pull = local3.pull

		while (local4 < pull)
		    local4 += 1
		endwhile
        

		if (local5 >= local6)
            goto INSN_183A4B30E
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local4 >= pull)
            goto INSN_183A4B287
        endif
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		//UNKNOWN CLASS OFFSET READ HERE
		  = local4.
		  = local4.
		local4 += 1

		INSN_183A4B287:

		if (local5 >= )
            goto INSN_183A4B305
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		this. = local4
		return this

		INSN_183A4B305:
		this. = local4

		INSN_183A4B30E:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FABRIKChain
	System.Void .ctor()
		this.pull = 1
		ulong local1 = 0
		this.pin = 1
		System.Int32[] local2 = new System.Int32[local1]
		this.children = local2

		base..ctor()
		return


