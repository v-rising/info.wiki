Type: NetworkedSpawnChainChildAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedSpawnChainChildAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.NetworkedSpawnChainChild>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedSpawnChainChildAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.NetworkedSpawnChainChild>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedSpawnChainChildAuthoring
	System.Void .ctor()

		base..ctor()
		return


