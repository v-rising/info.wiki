Type: MergeArchetypeVariationsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/MergeArchetypeVariationsJob
	System.Void Execute()

		System.Boolean boolean = this.TryDequeue()

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetFirstValue()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .TryGetNextValue()

		        if (boolean3 == False)
		        endif
                

		        .Add()

		        System.Boolean boolean4 = this.TryDequeue()

		        if (boolean4 == False)
		        endif
                
		        return


