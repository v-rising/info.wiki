Type: OffsetPose


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetPose
	System.Void Apply(RootMotion.FinalIK.IKSolverFullBodyBiped solver, System.Single weight)
		RootMotion.FinalIK.OffsetPose/EffectorLink[] effectorLinks = this.effectorLinks
		ulong local4 = 0

		while (local4 < effectorLinks.Length)
		    RootMotion.FinalIK.OffsetPose/EffectorLink effectorLink = effectorLinks[local4]
		    UnityEngine.Transform root = solver.root

		    UnityEngine.Quaternion rotation = .rotation

		    effectorLink.Apply()
		    RootMotion.FinalIK.OffsetPose/EffectorLink[] effectorLinks2 = this.effectorLinks
		    local4 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetPose
	System.Void Apply(RootMotion.FinalIK.IKSolverFullBodyBiped solver, System.Single weight, UnityEngine.Quaternion rotation)
		RootMotion.FinalIK.OffsetPose/EffectorLink[] effectorLinks = this.effectorLinks
		ulong local5 = 0

		while (local5 < effectorLinks.Length)
		    RootMotion.FinalIK.OffsetPose/EffectorLink effectorLink = effectorLinks[local5]

		    effectorLink.Apply()
		    RootMotion.FinalIK.OffsetPose/EffectorLink[] effectorLinks2 = this.effectorLinks
		    local5 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetPose
	System.Void .ctor()
		ulong local1 = 0
		RootMotion.FinalIK.OffsetPose/EffectorLink[] local2 = new RootMotion.FinalIK.OffsetPose/EffectorLink[local1]
		this.effectorLinks = local2

		base..ctor()
		return


