Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ModifyBuffResistancesDuringCast/Server
	static System.Void AbilityCastStarted(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& abilityData)
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.Script_ModifyBuffResistancesDuringCast_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_ModifyBuffResistancesDuringCast_DataServer>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ModifyBuffResistancesDuringCast_DataServer>()

		if (component != 0)

		    Unity.Entities.Entity prefabEntity = game.GetPrefabEntity()
		    ulong local9 = 0

		    Unity.Entities.Entity entity = .ApplyModification<Unity.Entities.Entity, ProjectM.ModifiableEntity>()
		      = entity.

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ModifyBuffResistancesDuringCast_DataServer>()

		    game.SetComponentImmediate<ProjectM.BuffResistances>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ModifyBuffResistancesDuringCast/Server
	static System.Void AbilityCastEnded(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& abilityData)
		ulong local3 = 0

		game.SetComponentImmediate<ProjectM.BuffResistances>()

		if (local3 != 0)

		    ProjectM.Gameplay.Scripting.Script_ModifyBuffResistancesDuringCast_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_ModifyBuffResistancesDuringCast_DataServer>()
		    ProjectM.PrefabGUID local6 = component.AssetPrefabGuid

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableEntity>()

		    game.SetComponentImmediate<ProjectM.BuffResistances>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ModifyBuffResistancesDuringCast/Server
	System.Void .ctor()

		base..ctor()
		return


