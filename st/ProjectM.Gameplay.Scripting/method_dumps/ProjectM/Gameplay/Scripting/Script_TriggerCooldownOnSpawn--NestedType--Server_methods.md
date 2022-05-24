Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_TriggerCooldownOnSpawn/Server
	static System.Void AbilityCastStarted(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& data)
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.Script_TriggerCooldownOnSpawn_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_TriggerCooldownOnSpawn_DataServer>()
		ProjectM.PrefabGUID triggerAbility = component.TriggerAbility

		Unity.Entities.Entity owner = game.GetOwner()

		System.Boolean boolean = game.TryGetComponent<ProjectM.AbilityCooldownData>()

		if (boolean != False)
		    System.Int32 local9 = triggerAbility.GuidHash

		    if ( == 0)

		        game.SetAbilityCooldown()
		    else

		        game.SetAbilityGroupCooldown()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_TriggerCooldownOnSpawn/Server
	System.Void .ctor()

		base..ctor()
		return


