Type: CurveReference


	Generated Pseudocode:

	Declaring Type: ProjectM.CurveReference
	System.Boolean get_IsValid()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.CurveReference
	System.Single Evaluate(System.Single time, System.Single duration, ProjectM.CurveCollection curveCollection, System.Boolean clamp)

		System.Boolean boolean = curveCollection.TryGetValue()

		if (boolean != False)

		    System.Single single = .Evaluate()

		    if (this.FlipY == False)
                goto INSN_182D2D1BC
            endif
		else
		endif
        
		return constant14



	Generated Pseudocode:

	Declaring Type: ProjectM.CurveReference
	System.Single Evaluate(System.Single t, ProjectM.CurveCollection curveCollection)

		System.Boolean boolean = curveCollection.TryGetValue()

		if (boolean != False)

		    System.Single single = .Evaluate(t) //(Single t)

		    if (this.FlipY == False)
                goto INSN_182D2D0F5
            endif
		else
		endif
        
		return constant13


