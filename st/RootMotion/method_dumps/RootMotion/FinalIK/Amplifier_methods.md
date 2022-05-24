Type: Amplifier


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Amplifier
	System.Void OnModifyOffset()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik

		if ( != 0)
		    RootMotion.FinalIK.Amplifier/Body[] bodies = this.bodies
		    ulong local3 = 0
		    System.Int32 length = bodies.Length

		    if (local3 >= length)
                goto INSN_183A39BEE
            endif
		    RootMotion.FinalIK.Amplifier/Body body = bodies[local3]
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		    System.Single weight = this.weight

		    System.Single deltaTime = base.deltaTime

		    body.Update(solver, weight, deltaTime) //(IKSolverFullBodyBiped solver, Single w, Single deltaTime)
		    local3 += 1
		endif
        

		UnityEngine.Transform transform = base.transform
		ulong local14 = 0

		RootMotion.Warning.Log("Amplifier needs the Fix Transforms option of the FBBIK to be set to true. Otherwise it might amplify to infinity, should the animator of the character stop because of culling.", transform, local14) //(String message, Transform context, Boolean logInEditMode)

		INSN_183A39BEE:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Amplifier
	System.Void .ctor()

		base..ctor()
		return


