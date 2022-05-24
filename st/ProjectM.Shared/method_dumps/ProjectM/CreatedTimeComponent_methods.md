Type: CreatedTimeComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CreatedTimeComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.CreatedTime>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreatedTimeComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CreatedTime>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CreatedTimeComponent
	System.Void .ctor()

		base..ctor()
		return


