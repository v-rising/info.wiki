Type: CastleIslandAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.CastleIsland>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CastleIsland>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleIslandAuthoring
	System.Void .ctor()

		base..ctor()
		return


