Type: CastleAreaPlacementRequirementAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleAreaPlacementRequirementAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.CastleBuilding.Placement.CastleAreaRequirementType castleAreaRequirement = this.CastleAreaRequirement
		System.Boolean blockPlacementOnRoads = this.BlockPlacementOnRoads
		System.Boolean blockPlacementNearVampires = this.BlockPlacementNearVampires
		System.Boolean allowPlaceInObjectsInRepairState = this.AllowPlaceInObjectsInRepairState

		System.Boolean boolean = .AddComponentData<ProjectM.CastleAreaRequirement>()

		if (this.CastleAreaRequirement == 1)
		    ulong local10 = 0

		    System.Boolean boolean2 = .AddComponentData<ProjectM.CastleBuilding.CastleAreaConnection>(entity, local10) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleAreaPlacementRequirementAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (this.CastleAreaRequirement == 1)

		    syncedCollection.Include<ProjectM.CastleBuilding.CastleAreaConnection>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleAreaPlacementRequirementAuthoring
	System.Void .ctor()
		this.CastleAreaRequirement = 1
		this.BlockPlacementOnRoads = True

		base..ctor()
		return


