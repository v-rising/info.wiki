Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction_DataServer>()

		ProjectM.Buff component2 = game.GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction_DataServer>()

		if (component2 != 0)
		    ulong local6 = 0

		    ProjectM.PrefabGUID prefabGUID = game.ApplyModification<ProjectM.PrefabGUID, ProjectM.ModifiablePrefabGUID>()
		      = prefabGUID.

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction_DataServer>()

		    game.SetComponentImmediate<ProjectM.FactionReference>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.FactionReference>()

		if (component2 != 0)
		    ProjectM.PrefabGUID local7 = component.Faction

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiablePrefabGUID>()

		    game.SetComponentImmediate<ProjectM.FactionReference>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyFaction/Server
	System.Void .ctor()

		base..ctor()
		return


