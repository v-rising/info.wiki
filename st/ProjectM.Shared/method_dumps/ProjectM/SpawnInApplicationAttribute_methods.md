Type: SpawnInApplicationAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnInApplicationAttribute
	System.Void .ctor(ProjectM.ApplicationType[] applications)

		base..ctor()
		ulong local3 = 0
		this.Application = local3

		if (applications != 0)
		    System.Int32 length = applications.Length

		    if (local3 < length)
		        ProjectM.ApplicationType applicationType = applications[local3]
		        local3 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()


