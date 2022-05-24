Type: RespawnPointOwnerComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointOwnerComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer> dynamicBuffer = .AddBuffer<ProjectM.RespawnPointOwnerBuffer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointOwnerComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.RespawnPointOwnerBuffer>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointOwnerComponent
	System.Void .ctor()

		base..ctor()
		return


