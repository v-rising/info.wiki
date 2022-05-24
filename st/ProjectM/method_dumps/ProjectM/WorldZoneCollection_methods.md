Type: WorldZoneCollection


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldZoneCollection
	static ProjectM.WorldZoneCollection Create(ProjectM.WorldZoneCollectionQueries queries)
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.Terrain.WorldZoneId> nativeArray2 = .ToComponentDataArray<ProjectM.Terrain.WorldZoneId>()

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkMetadata> nativeArray3 = .ToComponentDataArray<ProjectM.Terrain.TerrainChunkMetadata>()
		queries.ChunkMetadataQuery = local3
		queries.ZoneQuery = local5
		queries. = constant17
		return queries



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldZoneCollection
	static ProjectM.WorldZoneCollection Create(Unity.Entities.ComponentSystemBase system)
		ulong local1 = 0

		Unity.Entities.EntityManager entityManager = il2cppMethodInfo.EntityManager
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadata>()
		local4[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local9[0] = componentType2

		Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<ProjectM.Terrain.WorldZoneId> nativeArray2 = .ToComponentDataArray<ProjectM.Terrain.WorldZoneId>()

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkMetadata> nativeArray3 = .ToComponentDataArray<ProjectM.Terrain.TerrainChunkMetadata>()
		system. = local17
		system.m_StatePtr = local19
		system. = constant41

		.Dispose()

		.Dispose()
		return system
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldZoneCollection
	System.Void Dispose()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldZoneCollection
	System.Boolean TryFindZoneForPosition(Unity.Mathematics.float3 worldPosition, Unity.Entities.Entity& zoneEntity, ProjectM.Terrain.WorldZoneId& zoneId)
		System.Single local4 = worldPosition.z
		ulong local5 = 0

		ProjectM.Terrain.TerrainChunk local6 = ProjectM.Terrain.TerrainChunk.FromPosition()
		ulong local7 = 0

		if ( > local7)
		    Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkMetadata> local8 = this.TerrainChunkMetadatas
		    local8 += local7
		    ulong local9 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldZoneCollection
	System.Boolean TryFindZoneForWorldZoneId(ProjectM.Terrain.WorldZoneId zoneId, Unity.Entities.Entity& zoneEntity)
		ulong local3 = 0

		if (constant1 != local3)
		    ulong local4 = 0

		    if ( > local3)

		        System.Boolean boolean = .Equals()

		        if (boolean != False)
                    goto INSN_184A73B37
                endif
		        local4 += 1
		        local4 += 16
		    endif
            
		    ulong local9 = 0
		    zoneEntity.Index = local9
		    return local9

		    INSN_184A73B37:
		    zoneEntity.Index = 0
		endif
        
		zoneEntity.Index = local3
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldZoneCollection
	static System.Boolean TryGetUserZoneData(ProjectM.Terrain.WorldZoneId zoneId, Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZoneElement> userZoneDatas, ProjectM.UserMapZoneElement& userZoneData)
		ulong local3 = 0

		System.Int32 length = userZoneDatas.Length

		if (length > 0)

		    T item = .Item
		      = .
		    userZoneData.ZoneType = constant10
		    userZoneData.UserZoneEntity._Entity.Version = 0

		    System.Boolean isWorldZone = userZoneData.IsWorldZone()

		    if (isWorldZone != False)
                goto INSN_184A73C44
            endif
		    local3 += 1

		    System.Int32 length2 = userZoneDatas.Length
		endif
        
		ulong local10 = 0
		userZoneData.ZoneType = local10
		userZoneData.ZoneStartChunk = local10
		userZoneData.UserZoneEntity = local10
		userZoneData.UserZoneEntity._Entity.Version = local10
		return local10

		INSN_184A73C44:


