Type: UnlockedWaypointsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockedWaypointsAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedWaypointElement> dynamicBuffer = .AddBuffer<ProjectM.UnlockedWaypointElement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockedWaypointsAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.UnlockedWaypointElement>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockedWaypointsAuthoring
	System.Void .ctor()

		base..ctor()
		return


