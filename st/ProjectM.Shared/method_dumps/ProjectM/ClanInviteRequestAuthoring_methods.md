Type: ClanInviteRequestAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ClanInviteRequestAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.ClanInviteRequest>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClanInviteRequestAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ClanInviteRequest>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClanInviteRequestAuthoring
	System.Void .ctor()

		base..ctor()
		return


