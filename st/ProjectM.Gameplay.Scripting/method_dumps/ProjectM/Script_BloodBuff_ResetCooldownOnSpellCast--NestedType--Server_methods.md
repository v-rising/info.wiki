Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_ResetCooldownOnSpellCast/Server
	static System.Void AbilityCastFinished(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastFinishedData& data)
		Unity.Entities.Entity abilityGroup = data.AbilityGroup

		ProjectM.VBloodAbilityData component = game.GetComponent<ProjectM.VBloodAbilityData>(abilityGroup) //(Entity entity)

		if (component != 0)
		    Unity.Entities.Entity abilityGroup2 = data.AbilityGroup

		    ProjectM.VBloodAbilityData component2 = game.GetComponent<ProjectM.VBloodAbilityData>(abilityGroup2) //(Entity entity)

		    if (component2 != 6)

		        if (component2 == 5)
		        endif
                

		        Unity.Entities.Entity owner = game.GetOwner()
		        Unity.Entities.Entity ability = data.Ability

		        ProjectM.PrefabGUID component3 = game.GetComponent<ProjectM.PrefabGUID>(ability) //(Entity entity)
		        Unity.Entities.Entity abilityGroup3 = data.AbilityGroup
		        System.Int32 local12 = component3.GuidHash

		        ProjectM.AbilityChargesState component4 = game.GetComponent<ProjectM.PrefabGUID>(abilityGroup3) //(Entity entity)

		        if (component4 == 0)
		            ulong local14 = 0

		            game.SetAbilityCooldown()

		            game.SetAbilityGroupCooldown()
		        else
		            Unity.Entities.Entity abilityGroup4 = data.AbilityGroup

		            ProjectM.AbilityChargesState component5 = game.GetComponent<ProjectM.AbilityChargesState>(abilityGroup4) //(Entity entity)
		            ulong local17 = 0

		            game.SetAbilityCharges()
		        endif
                

		        game.DestroyImmediate()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_BloodBuff_ResetCooldownOnSpellCast/Server
	System.Void .ctor()

		base.OnCreateForCompiler()
		return


