Type: ServerDebugLogsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugLogsAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.ServerDebugLogs>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugLogsAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ServerDebugLogs>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugLogsAuthoring
	System.Void .ctor()

		base..ctor()
		return


