Type: VBloodAbilityReplaceBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodAbilityReplaceBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.VBloodAbilityReplaceBuff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodAbilityReplaceBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.VBloodAbilityReplaceBuff>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodAbilityReplaceBuffComponent
	System.Void .ctor()

		base..ctor()
		return


