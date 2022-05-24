Type: RoadPathfindingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.RoadPathfindingSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Pathfinding.WorldRoadGraphSystem existingSystem = world.GetExistingSystem<ProjectM.Pathfinding.WorldRoadGraphSystem>()
		this._RoadPathGraphSystem = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.RoadPathfindingRequest>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.RoadPathfindingResult>()
		local4[1] = componentType2

		[instruction error - managed method being called is null]
		this._PathfindingQuery = constant19

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.RoadPathfindingSystem
	System.Void OnUpdate()
		ProjectM.Pathfinding.WorldRoadGraphSystem _RoadPathGraphSystem = this._RoadPathGraphSystem
		ulong local2 = 0

		System.Boolean boolean = _RoadPathGraphSystem.TryGetWorldRoadGraph(local2) //(WorldRoadGraph& worldRoadGraph)

		if (boolean != False)

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.RoadPathfindingRequest> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.RoadPathfindingRequest>()

		    Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.RoadPathfindingResult> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Terrain.RoadPathfindingResult>()

		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.RoadTypePathfindingWeightsElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.RoadTypePathfindingWeightsElement>()
		    Unity.Entities.EntityQuery _PathfindingQuery = this._PathfindingQuery
		      = bufferFromEntity.

		    Unity.Jobs.JobHandle dependency = .Dependency

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Pathfinding.RoadPathfindingSystem/RoadPathfindingJob>()

		    base.set_Dependency()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.RoadPathfindingSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.RoadPathfindingSystem
	System.Void OnCreateForCompiler()
		ulong local1 = 0

		base..ctor(local1) //(Int32 lcid)
		return


