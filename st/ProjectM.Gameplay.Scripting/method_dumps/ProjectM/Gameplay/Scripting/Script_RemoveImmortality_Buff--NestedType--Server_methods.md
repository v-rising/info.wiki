Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RemoveImmortality_Buff/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Immortal>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Immortal>(local2, local2) //(Entity entity, T component)

		    if (local2 != 0)
		        ulong local3 = 0

		        game.SetComponentImmediate<ProjectM.Immortal>(local2, local3) //(Entity entity, T component)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RemoveImmortality_Buff/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Immortal>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Immortal>(local2, local2) //(Entity entity, T component)

		    if (local2 != 0)

		        game.SetComponentImmediate<ProjectM.Immortal>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RemoveImmortality_Buff/Server
	System.Void .ctor()

		base..ctor()
		return


