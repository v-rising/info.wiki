Type: PlaceTilemodelAbilityAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTilemodelAbilityAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.PlaceTilemodelAbility>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTilemodelAbilityAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.PlaceTilemodelAbility>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlaceTilemodelAbilityAuthoring
	System.Void .ctor()

		base..ctor()
		return


