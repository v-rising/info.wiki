Type: TimeScaleAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TimeScaleAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.TimeScale>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TimeScaleAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.TimeScale>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TimeScaleAuthoring
	System.Void .ctor()

		base..ctor()
		return


