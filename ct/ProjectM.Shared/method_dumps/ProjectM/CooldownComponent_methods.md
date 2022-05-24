Type: CooldownComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CooldownComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.AbilityCooldownState>(entity, local4) //(Entity entity, T componentData)
		ulong local6 = 0

		if (this.UseRandomCooldown != local6)
		else
		endif
        
		System.Single maxCooldown = this.MaxCooldown
		System.Boolean ignoreCooldownModifier = this.IgnoreCooldownModifier

		System.Boolean boolean2 = .AddComponentData<ProjectM.AbilityCooldownData>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CooldownComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AbilityCooldownState>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.AbilityCooldownData>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CooldownComponent
	System.Void .ctor()

		base..ctor()
		return


