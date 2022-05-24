Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyBuffResistances/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local3 = 0

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyBuffResistances_DataServer>()

		if (component != 0)

		    ProjectM.Gameplay.Scripting.Script_Buff_ModifyBuffResistances_DataServer component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_ModifyBuffResistances_DataServer>()
		    ProjectM.PrefabGUID local7 = component2.AssetPrefabGuid

		    Unity.Entities.Entity prefabEntity = game.GetPrefabEntity(local7) //(PrefabGUID prefabGuid)

		    Unity.Entities.Entity entity = .ApplyModification<Unity.Entities.Entity, ProjectM.ModifiableEntity>()
		      = entity.

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyBuffResistances_DataServer>()

		    game.SetComponentImmediate<ProjectM.BuffResistances>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyBuffResistances/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.BuffResistances>()

		if (component != 0)

		    ProjectM.Gameplay.Scripting.Script_Buff_ModifyBuffResistances_DataServer component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_ModifyBuffResistances_DataServer>()
		    ProjectM.PrefabGUID local8 = component2.AssetPrefabGuid

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableEntity>()

		    game.SetComponentImmediate<ProjectM.BuffResistances>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyBuffResistances/Server
	System.Void .ctor()

		base..ctor()
		return


