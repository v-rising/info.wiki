Type: <>c__DisplayClass_ChunkMapZoneSpawnOnLoad


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad
	System.Void OriginalLambdaBody(ProjectM.Terrain.TerrainChunkMetadataLoadedEvent& loadedEvent)
		ulong local4 = 0
		System.Int32 104 = 104
		System.Int32 84 = 84

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Scenes.ResolvedSectionEntity item2 = .Item

		    System.Boolean boolean = .TryGetValue()

		    if (boolean == False)
                goto INSN_1846FAC92
            endif
		      = boolean.
		    this.getChunkMetadata = constant44
		      = boolean.
		    this.getChunkMetadata = 
		      = boolean.
		    this.getChunkMetadata = constant44
		      = boolean.
		    this.getChunkMetadata = 
		      = boolean.
		    this.getChunkMetadata = constant44
		      = boolean.
		    this.getChunkMetadata = 
		      = boolean.
		    this.getChunkMetadata = constant44
		      = boolean.
		    this.getChunkMetadata = 
		      = boolean.
		      = boolean.
		    this.getChunkMetadata = constant44
		    this.getChunkMetadata = 
		    this.getChunkMetadata = boolean
		      = boolean.
		      = boolean.
		    this.metadatas = constant45
		      = boolean.
		    this.metadatas = 
		      = boolean.
		    this.metadatas = constant45
		      = boolean.
		    this.metadatas = 
		      = boolean.
		    this.metadatas = constant45
		      = boolean.
		    this.metadatas = 
		      = boolean.
		    this.metadatas = constant45
		      = boolean.
		    this.metadatas = 
		      = boolean.
		    this.metadatas = constant45
		    this.metadatas = 
		    this.metadatas = boolean

		    [instruction error - managed method being called is null]
		      = boolean.
		      = boolean.
		      = boolean.

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)
		        System.Int64 local26 = 1
		        System.UInt32 local28 = local26 + 1

		        ..ctor()

		        System.Byte item4 = .Item
		        local4 += 1
		        local4.m_value = item4
		        local4 += 1
		        System.Int64 local30 = 0x1004
		        ulong local31 = 0

		        ..ctor(local4, local30, local31) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		        System.Byte byte = .ReadByte()

		        if (byte != constant60)
		            System.Int32 2 = 2

		            ProjectM.Terrain.MapZoneSerialization/ZoneData zoneData = ProjectM.Terrain.MapZoneSerialization.DeserializeZone()
		              = zoneData.
		              = zoneData.
		              = zoneData.
		              = zoneData.

		            System.Int32 length2 = .Length

		            if (length2 > 0)

		                T item5 = .Item
		                  = .

		                System.Boolean boolean3 = .Equals()

		                if (boolean3 == False)
		                    local4 += 1

		                    System.Int32 length3 = .Length
		                else
		                endif
                        

		                System.Int32 length4 = .get_Length()
		                Unity.Entities.Entity zonePrefab = this.zonePrefab
		                ulong local48 = 0

		                Unity.Entities.Entity entity = .Instantiate(zonePrefab) //(Entity e)

		                .SetComponent<ProjectM.Terrain.MapZoneData>(entity, local48) //(Entity e, T component)
		                System.Int64 local50 = 0x80000000
		                System.Int64 local51 = 0x7FFFFFFF

		                Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZonePolygonVertexElement> dynamicBuffer = .SetBuffer<ProjectM.Terrain.MapZonePolygonVertexElement>()
		                ulong local54 = 0

		                Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()
		                Unity.Mathematics.float4 float4 = float4x4.c3

		                Unity.Mathematics.float3 position = MathExtensions.GetPosition()

		                System.Int32 int32 = .Add()

		                Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		                if (local51 >= int2) System.Int32 local66 = int2.x
		                if (local51 >= int2) System.Int32 local67 = int2.x
		                if (local50 <= int2) System.Int32 local68 = int2.x
		                if (local50 <= int2) System.Int32 local69 = int2.x
		                local53 += 1
		                local54 += 8

		                System.Boolean isCreated = int2.IsCreated

		                if (isCreated == False)
                            goto INSN_1846FA932
                        endif

		                Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZoneDiscoverableElement> dynamicBuffer2 = int2.SetBuffer<ProjectM.Terrain.MapZoneDiscoverableElement>(local54) //(Entity e)
		                ulong local72 = 0

		                System.Int32 int322 = int2.Add(local54) //(T elem)
		                local72 += 1
		                System.Int32 4 = 4

		                INSN_1846FA932:
		                System.Int32 local75 = local67 - 1
		                local69 += 1
		                local69 += 1

		                [instruction error - managed method being called is null]
		                ulong local79 = 0
		                ulong local80 = 0
		                ulong local81 = 0
		                  = local79.
		                local80.m_value = constant96
		                  = local79.
		                local80. = float4
		                  = local79.
		                local80. = constant96
		                  = local79.
		                local80. = float4
		                  = local79.
		                local80. = constant96
		                  = local79.
		                local80. = float4
		                  = local79.
		                local80. = constant96
		                  = local79.
		                local80. = float4
		                  = local79.
		                  = local79.
		                local80. = constant96
		                local80. = float4
		                local80. = local79

		                ProjectM.TileData tileData = ProjectM.Tiles.TileModelConversionSystem.CreateTileBlobData()

		                local80.Add()

		                .SetComponent<ProjectM.TileData>(entity, tileData) //(Entity e, T component)
		                Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		                .SetComponent<ProjectM.TileData>()
		                Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity
		                  = .
		                  = .
		                  = .

		                .SetComponent<Unity.Transforms.LocalToWorld>()
		                local69 += 1
		            endif
                    
		            local4 += 1

		            System.Int32 length5 = .Length
		        endif
                
		        return

		        INSN_1846FAC92:

		        UnityEngine.Debug.LogError("ChunkMapZoneData Initialization Error - This should never happen. Poke Zec.") //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad
	System.Void ReadFromDisplayClass(ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/<>c__DisplayClass6_0& displayClass)
		Unity.Entities.Entity zonePrefab = displayClass.zonePrefab
		  = displayClass.
		this.zonePrefab = zonePrefab
		this.getResolvedSections = constant1
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getChunkMetadata.m_Cache
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> metadatas = displayClass.metadatas
		this.metadatas = metadatas
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.TerrainChunkMetadata> getChunkMetadata = displayClass.getChunkMetadata
		this.getChunkMetadata = getChunkMetadata
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.MapZoneNameOverride> getZoneNameOverrides = displayClass.getZoneNameOverrides
		this.getChunkMetadata.m_Cache = m_Cache
		  = displayClass.
		this.getZoneNameOverrides = getZoneNameOverrides
		this. = m_Cache
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Collections.NativeList`1<ProjectM.TileData> systemOwnedBlobs = displayClass.systemOwnedBlobs
		this.systemOwnedBlobs = systemOwnedBlobs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad
	System.Void WriteToDisplayClass(ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/<>c__DisplayClass6_0& displayClass)
		Unity.Entities.Entity zonePrefab = this.zonePrefab
		  = this.
		displayClass.zonePrefab = zonePrefab
		displayClass.getResolvedSections = constant1
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getChunkMetadata.m_Cache
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> metadatas = this.metadatas
		displayClass.metadatas = metadatas
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.TerrainChunkMetadata> getChunkMetadata = this.getChunkMetadata
		displayClass.getChunkMetadata = getChunkMetadata
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.MapZoneNameOverride> getZoneNameOverrides = this.getZoneNameOverrides
		displayClass.getChunkMetadata.m_Cache = m_Cache
		  = this.
		displayClass.getZoneNameOverrides = getZoneNameOverrides
		displayClass. = m_Cache
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Collections.NativeList`1<ProjectM.TileData> systemOwnedBlobs = this.systemOwnedBlobs
		displayClass.systemOwnedBlobs = systemOwnedBlobs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Terrain.TerrainChunkMetadataLoadedEvent terrainChunkMetadataLoadedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.ChunkMapZoneSpawnOnLoad componentSystem, ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ChunkMapZoneSpawnOnLoad componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.MapZoneDataPacked> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Terrain.MapZoneDataPacked>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_MapZoneDataPacked_0 = constant10
		this._ComponentDataFromEntity_MapZoneDataPacked_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.RunWithoutJobSystem_00002592$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad <>c__DisplayClass_ChunkMapZoneSpawnOnLoad = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad>()
		return


