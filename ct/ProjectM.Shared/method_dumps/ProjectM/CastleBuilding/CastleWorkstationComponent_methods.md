Type: CastleWorkstationComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleWorkstationComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.CastleBuilding.CastleFloorTypes matchingFloorType = this.MatchingFloorType
		ProjectM.ServantType bonusServantType = this.BonusServantType

		System.Boolean boolean = .AddComponentData<ProjectM.CastleWorkstation>()

		System.Boolean boolean2 = .AddComponent<ProjectM.CastleBuilding.CastleRoomConnection>(entity) //(Entity entity)

		System.Boolean boolean3 = .AddComponent<ProjectM.StationServants>(entity) //(Entity entity)
		ulong local10 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean4 = .AddComponentData<ProjectM.WorkstationAssignedServant>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleWorkstationComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CastleWorkstation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.StationServants>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleWorkstationComponent
	System.Void .ctor()

		base..ctor()
		return


