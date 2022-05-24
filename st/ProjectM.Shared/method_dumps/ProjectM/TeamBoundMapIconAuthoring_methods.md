Type: TeamBoundMapIconAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TeamBoundMapIconAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.TeamBoundMapIcon>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamBoundMapIconAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Team>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamBoundMapIconAuthoring
	System.Void .ctor()

		base..ctor()
		return


