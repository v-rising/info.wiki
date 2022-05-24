Type: FollowerOwnerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.FollowerOwnerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.FollowerBuffer> dynamicBuffer = .AddBuffer<ProjectM.FollowerBuffer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FollowerOwnerAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.FollowerBuffer>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FollowerOwnerAuthoring
	System.Void .ctor()

		base..ctor()
		return


