Type: PlayerTeamComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeamComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.UserTeam>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeamComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.UserTeam>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerTeamComponent
	System.Void .ctor()

		base..ctor()
		return


