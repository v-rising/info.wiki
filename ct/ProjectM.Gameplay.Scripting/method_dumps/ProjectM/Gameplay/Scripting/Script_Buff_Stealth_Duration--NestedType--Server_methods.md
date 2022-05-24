Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Stealthable>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Stealthable>(local2, local2) //(Entity entity, T component)

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration_DataServer>()

		        System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		        game.SetComponentImmediate<ProjectM.Stealthable>()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration_DataServer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		System.Boolean boolean = game.TryGetComponent<ProjectM.Age>()

		if (boolean != False)

		    ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration_DataServer>()

		    ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration/Server.TryRemoveModification(game, self) //(ServerGameManager& game, SelfServer& self)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration/Server.TryRemoveModification(game, self) //(ServerGameManager& game, SelfServer& self)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration/Server
	static System.Void TryRemoveModification(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Stealthable>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Stealthable>(local2, local2) //(Entity entity, T component)

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration_DataServer>()

		        [instruction error - managed method being called is null]

		        if (component == 0)

		            System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()
		            ulong local7 = 0

		            game.SetComponentImmediate<ProjectM.Stealthable>(local2, local2) //(Entity entity, T component)

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration_DataServer>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Stealth_Duration/Server
	System.Void .ctor()

		base..ctor()
		return


