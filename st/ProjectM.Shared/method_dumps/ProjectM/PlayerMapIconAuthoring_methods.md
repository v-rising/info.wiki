Type: PlayerMapIconAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapIconAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.PlayerMapIcon>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapIconAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.PlayerMapIcon>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapIconAuthoring
	System.Void .ctor()

		base..ctor()
		return


