Type: IKMapping


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping
	System.Boolean IsValid(RootMotion.FinalIK.IKSolver solver, System.String& message)
		return True



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping
	System.Void Initiate(RootMotion.FinalIK.IKSolverFullBody solver)



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping
	System.Boolean BoneIsValid(UnityEngine.Transform bone, RootMotion.FinalIK.IKSolver solver, System.String& message, RootMotion.Warning/Logger logger)
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bone, local6) //(Object x, Object y)

		if (boolean == False)

		    RootMotion.FinalIK.IKSolver/Point point = solver.GetPoint(bone) //(Transform transform)

		    if (point != 0)
		        return True
		    endif
            

		    System.String name = bone.name

		    System.String string = System.String.Concat("IKMappingLimb is referencing to a bone '", name, "' that does not excist in the Node Chain.") //(String str0, String str1, String str2)
		    message. = string
		else
		    message. = "IKMappingLimb contains a null reference."
		endif
        

		if (constant25 == 0)
            goto INSN_1850E453B
        endif

		[instruction error - managed method being called is null]

		INSN_1850E453B:
		ulong local14 = 0
		return local14
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping
	UnityEngine.Vector3 SolveFABRIKJoint(UnityEngine.Vector3 pos1, UnityEngine.Vector3 pos2, System.Single length)
		System.Single single = pos2.z

		UnityEngine.Vector3 normalized = .normalized
		System.Single single2 = normalized.z
		length = single
		single = length
		this. = single2
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping
	System.Void .ctor()
		ulong local1 = 0

		this.Initiate(local1) //(IKSolverFullBody solver)
		return


