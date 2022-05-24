Type: ServerDebugViewDataAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugViewDataAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.ServerDebugViewData>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugViewDataAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ServerDebugViewData>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerDebugViewDataAuthoring
	System.Void .ctor()

		base..ctor()
		return


