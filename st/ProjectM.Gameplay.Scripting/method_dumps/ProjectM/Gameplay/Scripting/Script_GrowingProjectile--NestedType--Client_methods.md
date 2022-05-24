Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GrowingProjectile/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = game.TryGetBuffer<ProjectM.EntitySequence>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.EntitySequence>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = game.TryGetBuffer<ProjectM.EntitySequence>()

		        if (boolean3 != False)

		            System.Boolean boolean4 = game.TryGetBuffer<ProjectM.EntitySequence>()

		            if (boolean4 != False)

		                System.Int32 length = .Length

		                if (length > 0)

		                    ProjectM.EntitySequence item = .Item

		                    .set_Item(local2, item) //(Int32 index, T value)
		                    local2 += 1

		                    System.Int32 length2 = .Length
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GrowingProjectile/Client
	System.Void .ctor()

		base..ctor()
		return


