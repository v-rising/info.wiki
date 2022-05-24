Type: ComponentInWorldAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.ComponentInWorldAttribute
	System.Void .ctor(ProjectM.WorldType[] worlds)

		base..ctor()
		ulong local3 = 0
		this.WorldTypes = local3

		if (worlds != 0)
		    System.Int32 length = worlds.Length

		    if (local3 < length)
		        ProjectM.WorldType worldType = worlds[local3]
		        local3 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()


