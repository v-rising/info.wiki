Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataClient>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataClient>()

		    if (local2 != 0)

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataClient>()

		        if (local2 != 0)

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataClient>()

		            if (local2 != 0)

		                System.Boolean boolean = game.Exists()

		                if (boolean != False)

		                    game.Destroy()

		                    game.PlaySequence()
		                endif
                        

		                ProjectM.SequenceState sequenceState = game.PlaySequenceOneShot()

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataClient>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff/Client
	static System.Void Destroy(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataClient>()

		if (boolean != False)

		    System.Boolean boolean2 = game.Exists(local2) //(Entity entity)

		    if (boolean2 != False)

		        game.Destroy(local2) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff/Client
	System.Void .ctor()

		base.OnCreateForCompiler()
		return


