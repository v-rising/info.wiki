Type: VRIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page16.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_v_r_i_k.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK
	System.Void OpenSetupTutorial()

		UnityEngine.Application.OpenURL("https://www.youtube.com/watch?v=6Pfx7lYQiIA&feature=youtu.be") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK
	System.Void AutoDetectReferences()

		UnityEngine.Transform transform = base.transform

		System.Boolean boolean = RootMotion.FinalIK.VRIK/References.AutoDetectReferences()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK
	System.Void GuessHandOrientations()
		RootMotion.FinalIK.IKSolverVR solver = this.solver
		RootMotion.FinalIK.VRIK/References references = this.references
		ulong local4 = 0

		solver.GuessHandOrientations(references, local4) //(References references, Boolean onlyIfZero)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK
	RootMotion.FinalIK.IKSolver GetIKSolver()
		RootMotion.FinalIK.IKSolverVR solver = this.solver
		return solver



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK
	System.Void InitiateSolver()
		RootMotion.FinalIK.VRIK/References references = this.references

		System.Boolean isEmpty = references.isEmpty

		if (isEmpty != False)

		    UnityEngine.Transform transform = base.transform

		    System.Boolean boolean = RootMotion.FinalIK.VRIK/References.AutoDetectReferences()
		endif
        
		RootMotion.FinalIK.VRIK/References references2 = this.references

		System.Boolean isFilled = references2.isFilled

		if (isFilled == False)
            goto INSN_185113183
        endif
		RootMotion.FinalIK.IKSolverVR solver = this.solver
		RootMotion.FinalIK.VRIK/References references3 = this.references

		solver.SetToReferences(references3) //(References references)

		INSN_185113183:

		base.InitiateSolver()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK
	System.Void UpdateSolver()
		RootMotion.FinalIK.VRIK/References references = this.references
		UnityEngine.Transform root = references.root
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(root, local4) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.VRIK/References references2 = this.references
		    UnityEngine.Transform root2 = references2.root

		    UnityEngine.Vector3 localScale = .localScale
		    System.Single single = localScale.z

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single2 = zero.z

		    System.Boolean boolean2 = UnityEngine.Vector3.op_Equality()

		    if (boolean2 != False)

		        UnityEngine.Transform transform = base.transform

		        UnityEngine.Debug.LogError("VRIK Root Transform's scale is zero, can not update VRIK. Make sure you have not calibrated the character to a zero scale.", transform) //(Object message, Object context)
		        ulong local20 = 0

		        base.enabled = local20
		        return
		    endif
            

		    base.UpdateSolver()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK
	System.Void .ctor()
		RootMotion.FinalIK.VRIK/References references = new RootMotion.FinalIK.VRIK/References()

		references..ctor()
		this.references = references
		RootMotion.FinalIK.IKSolverVR iKSolverVR = new RootMotion.FinalIK.IKSolverVR()

		iKSolverVR..ctor()
		this.solver = iKSolverVR

		base..ctor()
		return


