Type: PathfindingTerrainDataBuffersReadOnly


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly
	static ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly FromSystem(Unity.Entities.SystemBase system)

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement1> bufferFromEntity = .GetBufferFromEntity<ProjectM.Pathfinding.PathfindingTerrainDataElement1>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement2> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Pathfinding.PathfindingTerrainDataElement2>()
		  = bufferFromEntity2.
		system. = local2
		system.m_StatePtr = local3
		system. = 0
		system. = 0
		system. = 0
		return system
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrainDataBuffersReadOnly
	Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> GetBufferFromEntity(Unity.Entities.Entity entity, ProjectM.Pathfinding.PathfindingAgentSize agentSize)
		ulong local3 = 0

		if (il2cppMethodInfo == 1)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.TerrainData> dynamicBuffer = .Reinterpret<ProjectM.Pathfinding.TerrainData>()
		else

		    if (il2cppMethodInfo != 2)

		        UnityEngine.Debug.LogError("Pathfinding Agent has a larger MapCollision radius than we support. Radius must be less than 2 tiles.") //(Object message)
		    endif
            

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.TerrainData> dynamicBuffer2 = .Reinterpret<ProjectM.Pathfinding.TerrainData>()
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		this.One = constant26
		return this


