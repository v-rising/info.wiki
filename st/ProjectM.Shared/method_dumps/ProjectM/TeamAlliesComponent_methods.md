Type: TeamAlliesComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TeamAlliesComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> dynamicBuffer = .AddBuffer<ProjectM.TeamAllies>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamAlliesComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.TeamAllies>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeamAlliesComponent
	System.Void .ctor()

		base..ctor()
		return


