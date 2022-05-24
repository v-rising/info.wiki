Type: ProgressionMapperAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionMapperAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.ProgressionMapper>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionMapperAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ProgressionMapper>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionMapperAuthoring
	System.Void .ctor()

		base..ctor()
		return


