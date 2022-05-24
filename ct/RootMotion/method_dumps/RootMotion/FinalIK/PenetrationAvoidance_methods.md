Type: PenetrationAvoidance


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.PenetrationAvoidance
	System.Void OnModifyOffset()
		RootMotion.FinalIK.PenetrationAvoidance/Avoider[] avoiders = this.avoiders
		ulong local2 = 0
		System.Int32 length = avoiders.Length

		if (local2 < length)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		    RootMotion.FinalIK.PenetrationAvoidance/Avoider avoider = avoiders[local2]
		    System.Single weight = this.weight
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver

		    avoider.Solve(solver, weight) //(IKSolverFullBodyBiped solver, Single weight)
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.PenetrationAvoidance
	System.Void .ctor()
		this.weight = 1

		base..ctor()
		return


