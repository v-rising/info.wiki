Type: CastleHeartComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleHeartComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.CastleHeart>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleHeartComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CastleBuilding.CastleHeart>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleHeartComponent
	System.Void .ctor()

		base..ctor()
		return


