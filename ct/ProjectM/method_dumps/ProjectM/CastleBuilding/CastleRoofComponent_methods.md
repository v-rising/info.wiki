Type: CastleRoofComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleRoofComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.CastleBuilding.CastleRoof>(entity) //(Entity entity)

		System.Boolean boolean2 = .AddComponent<ProjectM.CastleBuilding.CastleRoofOrnaments>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleRoofComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CastleBuilding.CastleRoofOrnaments>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleRoofComponent
	System.Void .ctor()

		base..ctor()
		return


