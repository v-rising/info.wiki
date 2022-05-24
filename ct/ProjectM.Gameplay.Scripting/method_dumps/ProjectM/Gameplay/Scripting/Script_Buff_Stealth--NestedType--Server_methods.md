Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Stealth/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Stealthable>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Stealthable>()

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_Buff_Stealth_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Stealth_DataServer>()
		        ulong local4 = 0

		        System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		        System.Boolean boolean2 = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		        game.SetComponentImmediate<ProjectM.Stealthable>()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_Stealth_DataServer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Stealth/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Stealthable>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Stealthable>()

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_Buff_Stealth_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Stealth_DataServer>()

		        System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()

		        System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableBool>()

		        game.SetComponentImmediate<ProjectM.Stealthable>()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_Stealth_DataServer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Stealth/Server
	System.Void .ctor()

		base..ctor()
		return


