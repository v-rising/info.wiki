Type: ProcessDelayedWriteTilePositionTasks


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem/ProcessDelayedWriteTilePositionTasks
	System.Void Execute()
		ulong local1 = 0

		System.Boolean boolean = this.TryDequeue(local1) //(T& item)

		if (boolean != False)

		    .set_Item()

		    System.Boolean boolean2 = this.TryDequeue(local1) //(T& item)

		    if (boolean2 == False)
		    endif
            
		    return


