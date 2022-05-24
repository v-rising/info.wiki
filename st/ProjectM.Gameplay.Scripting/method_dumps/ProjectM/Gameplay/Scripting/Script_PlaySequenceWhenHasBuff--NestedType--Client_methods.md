Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff_DataShared>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		System.Boolean boolean = game.TryGetBuff()

		if (boolean != False)

		    game.PlaySequence()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff_DataShared>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlaySequenceWhenHasBuff/Client
	System.Void .ctor()

		base..ctor()
		return


