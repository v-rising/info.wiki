Type: EditorIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.EditorIK
	System.Void Start()
		ulong local1 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)

		    RootMotion.FinalIK.IK component = base.GetComponent<RootMotion.FinalIK.IK>()
		    this.ik = component
		    RootMotion.FinalIK.IK iK = this.ik

		    RootMotion.FinalIK.IKSolver iKSolver = iK.GetIKSolver()
		    RootMotion.FinalIK.IK iK2 = this.ik

		    UnityEngine.Transform transform = iK2.transform

		    iKSolver.Initiate(transform) //(Transform root)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.EditorIK
	System.Void Update()
		ulong local1 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)
		    RootMotion.FinalIK.IK iK = this.ik
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(iK, local5) //(Object x, Object y)

		    if (boolean == False)
		        RootMotion.FinalIK.IK iK2 = this.ik

		        if ( != boolean)

		            RootMotion.FinalIK.IKSolver iKSolver = iK2.GetIKSolver()

		            iKSolver.FixTransforms()
		        endif
                

		        RootMotion.FinalIK.IKSolver iKSolver2 = iK2.GetIKSolver()

		        iKSolver2.Update()
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.EditorIK
	System.Void .ctor()

		base..ctor()
		return


