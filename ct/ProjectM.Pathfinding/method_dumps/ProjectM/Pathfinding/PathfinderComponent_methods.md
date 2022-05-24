Type: PathfinderComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfinderComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Boolean useSmoothing = this.UseSmoothing
		System.Int32 maxExpansions = this.MaxExpansions
		ProjectM.Pathfinding.PathfinderComponent/TerrainWeightData terrainData = this.TerrainData
		System.Byte road = terrainData.Road
		ulong local9 = 0
		ulong local11 = 0

		maxExpansions.Set(local11, road) //(TerrainType terrainType, Byte value)
		System.Byte grass = terrainData.Grass

		maxExpansions.Set(1, grass) //(TerrainType terrainType, Byte value)
		System.Byte door = terrainData.Door

		maxExpansions.Set(2, door) //(TerrainType terrainType, Byte value)
		System.Byte fire = terrainData.Fire

		maxExpansions.Set(4, fire) //(TerrainType terrainType, Byte value)

		Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> dynamicBuffer = .AddBuffer<ProjectM.Pathfinding.PathBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.Pathfinding.UnsmoothedPathBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>()
		System.Int32 84 = 84

		System.Boolean boolean = .AddComponentData<ProjectM.Pathfinding.LastPathRequest>()

		System.Boolean boolean2 = .AddComponentData<ProjectM.Pathfinding.Pathfinder>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfinderComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfinderComponent
	System.Void .ctor()

		base..ctor()
		return


