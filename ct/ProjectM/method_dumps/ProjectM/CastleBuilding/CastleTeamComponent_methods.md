Type: CastleTeamComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleTeamComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.CastleTeam>(entity, local4) //(Entity entity, T componentData)
		ulong local6 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.CastleBuilding.CastleAreaConnection>(entity, local6) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleTeamComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CastleBuilding.CastleAreaConnection>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleTeamComponent
	System.Void .ctor()

		base..ctor()
		return


