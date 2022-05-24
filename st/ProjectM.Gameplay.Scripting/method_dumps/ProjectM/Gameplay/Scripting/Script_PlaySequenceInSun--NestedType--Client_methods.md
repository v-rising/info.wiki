Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		System.Int32 96 = 96

		ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun_DataShared>()
		ProjectM.SequenceGUID buffSequence = component.BuffSequence

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun_DataShared>()

		if (component2 != 0)

		    if ( != 0)

		        game.PlaySequence()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun_DataShared>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceInSun/Client
	System.Void .ctor()

		base..ctor()
		return


