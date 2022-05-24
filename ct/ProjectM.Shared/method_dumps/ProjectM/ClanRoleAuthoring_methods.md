Type: ClanRoleAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ClanRoleAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.ClanRole>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClanRoleAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ClanRole>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClanRoleAuthoring
	System.Void .ctor()

		base..ctor()
		return


