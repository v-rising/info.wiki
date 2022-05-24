Type: Poser


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Poser
	System.Void UpdateManual()

		this.AutoMapping()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Poser
	System.Void UpdateSolver()
		System.Boolean initiated = this.initiated

		if (initiated == False)
		     += 376
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Boolean initiated2 = this.initiated

		    if (initiated2 == False)
                goto INSN_184FEEE71
            endif
		endif
        

		this.AutoMapping()
		return

		INSN_184FEEE71:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Poser
	System.Void InitiateSolver()

		if (this.initiated == False)

		    this.InitiatePoser()
		    this.initiated = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Poser
	System.Void FixTransforms()

		if (this.initiated != False)

		    this.AutoMapping()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Poser
	System.Void .ctor()
		this.weight = 1
		this.localRotationWeight = 1
		this.fixTransforms = True

		base..ctor()
		return


