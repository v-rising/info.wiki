Type: ConvertDirtyBoundsToList


	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager/ConvertDirtyBoundsToList
	System.Void Execute()
		ulong local1 = 0

		.Clear()

		System.Boolean boolean = this.TryDequeue(local1) //(T& item)

		if (boolean != False)

		    .Add(local1) //(T& value)

		    System.Boolean boolean2 = this.TryDequeue(local1) //(T& item)

		    if (boolean2 == False)
		    endif
            
		    return


