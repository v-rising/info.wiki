Type: Script_TriggerCooldownOnSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_TriggerCooldownOnSpawn
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent triggerAbility = this.TriggerAbility
		ulong local5 = 0
		System.Single customCooldown = this.CustomCooldown
		System.Boolean fetchAbilityBaseCooldown = this.FetchAbilityBaseCooldown

		System.Int32 guidHash = triggerAbility.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_TriggerCooldownOnSpawn_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_TriggerCooldownOnSpawn
	System.Void .ctor()
		this.FetchAbilityBaseCooldown = True

		base..ctor()
		return


