Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Wounded/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		ProjectM.Gameplay.Scripting.Script_Wounded_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		if (constant14 != 0)

		    ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		    if (component2 != 0)

		        game.PlaySequence()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Wounded/Client
	System.Void .ctor()

		base..ctor()
		return


