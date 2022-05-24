Type: TortureAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TortureAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Torture>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TortureAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Torture>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TortureAuthoring
	System.Void .ctor()

		base..ctor()
		return


