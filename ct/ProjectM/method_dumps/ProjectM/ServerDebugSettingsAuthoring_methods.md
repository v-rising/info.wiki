Type: ServerDebugSettingsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettingsAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.SyncedServerDebugSettings>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettingsAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.SyncedServerDebugSettings>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugSettingsAuthoring
	System.Void .ctor()

		base..ctor()
		return


