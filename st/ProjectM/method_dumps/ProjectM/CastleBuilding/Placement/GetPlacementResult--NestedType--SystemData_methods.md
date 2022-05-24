Type: SystemData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
	System.Boolean HasLocalBuildingDebuggingSingleton()

		System.Boolean boolean = .HasSingleton()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
	static ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData Create(Unity.Entities.World world)
		System.Int32 120 = 120

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = il2cppMethodInfo.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()

		ProjectM.PrefabCollectionSystem existingSystem2 = il2cppMethodInfo.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		ProjectM.Terrain.TerrainManager existingSystem3 = il2cppMethodInfo.GetExistingSystem<ProjectM.Terrain.TerrainManager>()

		ProjectM.CastleBuilding.CastleAreasTeamsSystem existingSystem4 = il2cppMethodInfo.GetExistingSystem<ProjectM.CastleBuilding.CastleAreasTeamsSystem>()

		ProjectM.CastleBuilding.ApplyPlacementHistorySystem existingSystem5 = il2cppMethodInfo.GetExistingSystem<ProjectM.CastleBuilding.ApplyPlacementHistorySystem>()

		[instruction error - managed method being called is null]

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()

		il2cppMethodInfo..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		world. = constant30
		world.m_SystemLookup = 
		world.<Systems>k__BackingField = constant30
		world.m_Unmanaged.m_EntityManager = 
		world.m_TimeSingletonQuery = constant30
		world.<QuitUpdate>k__BackingField = 
		world. = constant30
		return world
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
	System.Void Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
	ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData Prepare()

		this..ctor()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
	ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData CreateJobData(Unity.Entities.ComponentSystemBase systemBase)

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData prepareJobData = .Prepare()
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.

		ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData jobData = .CreateJobData()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
	ProjectM.CastleBuilding.Placement.FullPlacementJobData CreateFullJobData(Unity.Entities.ComponentSystemBase systemBase, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData prepareJobData = .Prepare()
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		  = prepareJobData.
		Unity.Collections.Allocator m_DeprecatedAllocator = prepareJobData._ApplyPlacementHistoryTileModelsToMove.m_DeprecatedAllocator

		ProjectM.CastleBuilding.Placement.FullPlacementJobData fullPlacementJobData = .CreateFullJobData()
		return this


