Type: CastleRoomComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleRoomComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.CastleBuilding.CastleRoom>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomFloorsBuffer> dynamicBuffer = .AddBuffer<ProjectM.CastleBuilding.CastleRoomFloorsBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomWallsBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.CastleBuilding.CastleRoomWallsBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomMissingWallsBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.CastleBuilding.CastleRoomMissingWallsBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer> dynamicBuffer4 = .AddBuffer<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleRoomComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.CastleBuilding.CastleRoom>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleRoomComponent
	static System.Void AddComponents(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager)

		System.Boolean boolean = .AddComponent<ProjectM.CastleBuilding.CastleRoom>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomFloorsBuffer> dynamicBuffer = .AddBuffer<ProjectM.CastleBuilding.CastleRoomFloorsBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomWallsBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.CastleBuilding.CastleRoomWallsBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomMissingWallsBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.CastleBuilding.CastleRoomMissingWallsBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer> dynamicBuffer4 = .AddBuffer<ProjectM.CastleBuilding.CastleRoomWorkstationsBuffer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleRoomComponent
	System.Void .ctor()

		base..ctor()
		return


