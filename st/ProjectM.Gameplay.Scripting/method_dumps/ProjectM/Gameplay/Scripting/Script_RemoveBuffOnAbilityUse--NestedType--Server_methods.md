Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RemoveBuffOnAbilityUse/Server
	static System.Void AbilityCastStarted(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& castData)
		ulong local3 = 0

		System.Boolean boolean = game.TryGetComponents<ProjectM.EntityOwner, ProjectM.Gameplay.Scripting.Script_RemoveBuffOnAbilityUseData>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetBuff(local3, local3, local3) //(Entity entity, PrefabGUID entityGUID, Entity& buff)

		    if (boolean2 != False)

		        game.Destroy(local3) //(Entity entity)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RemoveBuffOnAbilityUse/Server
	System.Void .ctor()

		base..ctor()
		return


