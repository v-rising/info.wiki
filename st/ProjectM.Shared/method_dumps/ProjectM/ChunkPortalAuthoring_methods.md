Type: ChunkPortalAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single single = this.InPositionOffset.z

		System.Boolean boolean = .AddComponentData<ProjectM.ChunkPortal>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ChunkPortal>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkPortalAuthoring
	System.Void .ctor()

		base..ctor()
		return


