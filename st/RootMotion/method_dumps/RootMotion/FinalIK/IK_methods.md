Type: IK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IK
	System.Void UpdateSolver()

		RootMotion.FinalIK.IKSolver iKSolver = this.GetIKSolver()

		if (iKSolver.<initiated>k__BackingField == False)

		    this.InitiateSolver()
		endif
        

		RootMotion.FinalIK.IKSolver iKSolver2 = this.GetIKSolver()

		if (iKSolver2.<initiated>k__BackingField == False)
            goto INSN_1839C1367
        endif

		RootMotion.FinalIK.IKSolver iKSolver3 = this.GetIKSolver()
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = iKSolver3.OnPreUpdate

		if (onPreUpdate == 0)
            goto INSN_1839C1324
        endif

		onPreUpdate.Invoke()

		INSN_1839C1324:

		if (iKSolver3.firstInitiation == False)
            goto INSN_1839C1339
        endif
		UnityEngine.Transform root = iKSolver3.root

		iKSolver3.Initiate(root) //(Transform root)

		INSN_1839C1339:

		if (iKSolver3.<initiated>k__BackingField == False)
            goto INSN_1839C1367
        endif

		iKSolver3.OnUpdate()
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = iKSolver3.OnPostUpdate

		if (onPostUpdate == 0)
            goto INSN_1839C1367
        endif

		onPostUpdate.Invoke()
		return

		INSN_1839C1367:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IK
	System.Void InitiateSolver()

		RootMotion.FinalIK.IKSolver iKSolver = this.GetIKSolver()

		if (iKSolver.<initiated>k__BackingField == False)

		    RootMotion.FinalIK.IKSolver iKSolver2 = this.GetIKSolver()

		    UnityEngine.Transform transform = base.transform

		    iKSolver2.Initiate(transform) //(Transform root)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IK
	System.Void FixTransforms()

		RootMotion.FinalIK.IKSolver iKSolver = this.GetIKSolver()

		if (iKSolver.<initiated>k__BackingField != False)

		    RootMotion.FinalIK.IKSolver iKSolver2 = this.GetIKSolver()

		    RootMotion.FinalIK.IKSolver/Point[] points = iKSolver2.GetPoints()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IK
	System.Void .ctor()

		base..ctor()
		return


