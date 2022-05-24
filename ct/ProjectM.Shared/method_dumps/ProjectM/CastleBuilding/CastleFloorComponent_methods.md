Type: CastleFloorComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.CastleFloor>()

		System.Boolean boolean2 = .AddComponent<ProjectM.CastleBuilding.CastleFloorRoof>(entity) //(Entity entity)

		System.Boolean boolean3 = .AddComponent<ProjectM.CastleBuilding.CastleRoomConnection>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CastleBuilding.CastleRoomConnection>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.CastleBuilding.CastleFloorRoof>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleFloorComponent
	System.Void .ctor()

		base..ctor()
		return


