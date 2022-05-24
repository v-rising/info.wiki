Type: SetMinionSpawnCooldownOnDeathAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SetMinionSpawnCooldownOnDeathAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (constant1 == 0)
		endif
        
		ProjectM.PrefabGuidComponent abilityToSetOnCooldown = this.AbilityToSetOnCooldown

		System.Int32 guidHash = abilityToSetOnCooldown.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.SetMinionSpawnCooldownOnDeath>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetMinionSpawnCooldownOnDeathAuthoring
	System.Void .ctor()

		base..ctor()
		return


