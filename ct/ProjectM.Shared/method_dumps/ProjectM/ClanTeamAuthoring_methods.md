Type: ClanTeamAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ClanTeamAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.ClanTeam>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClanTeamAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ClanTeam>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClanTeamAuthoring
	System.Void .ctor()

		base..ctor()
		return


