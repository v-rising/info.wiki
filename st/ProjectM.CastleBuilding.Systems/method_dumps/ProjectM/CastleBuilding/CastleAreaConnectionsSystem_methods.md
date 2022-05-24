Type: CastleAreaConnectionsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CastleBuilding.CastleAreasTeamsSystem existingSystem2 = world2.GetExistingSystem<ProjectM.CastleBuilding.CastleAreasTeamsSystem>()
		this._CastleAreasTeamsSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem3 = world3.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 112 = 112
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAndComplete = .GetChunksAndComplete()
		ProjectM.CastleBuilding.CastleAreasTeamsSystem _CastleAreasTeamsSystem = this._CastleAreasTeamsSystem

		Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsAndComplete = .GetTeamsAndComplete()
		System.Boolean debugLog = this.DebugLog

		Unity.Entities.World world = base.World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world) //(World world)
		ulong local18 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ControllableAreaIdBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.ControllableAreaIdBuffer>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeartConnection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeartConnection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileCastleAreaTag> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TileCastleAreaTag>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TileData>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> bufferFromEntity2 = .GetBufferFromEntity<Unity.Entities.LinkedEntityGroup>()
		  = bufferFromEntity2.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap

		ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(_TileModelSpatialLookupMap) //(ComponentSystemBase system)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = lookupParamsAndComplete.BoundsType
		Unity.Entities.LookupCache m_Cache7 = lookupParamsAndComplete.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = lookupParamsAndComplete.DestroyType
		Unity.Entities.LookupCache m_Cache8 = lookupParamsAndComplete.DestroyType.m_Cache

		System.Boolean isReadOnly = base.IsReadOnly

		.ScheduleTimeInitialize(this, local18) //(CastleAreaConnectionsSystem componentSystem, <>c__DisplayClass6_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CastleAreaConnectionsJob_entityQuery = this.<>CastleAreaConnectionsJob_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CastleAreaConnectionsJob_profilerMarker = this.<>CastleAreaConnectionsJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant73 == 0)

		    .WriteToDisplayClass(local18) //(<>c__DisplayClass6_0& displayClass)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem
	System.Boolean TryGetCastleAreaFromTerrainChunk(ProjectM.TilePosition tilePosition, ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ControllableAreaIdBuffer> getControllableAreaIdBuffer, ProjectM.CastleBuilding.CastleArea& castleArea)
		  = getControllableAreaIdBuffer.
		. = 0

		System.Boolean boolean = ProjectM.CastleBuilding.CastleAreaConnectionsSystem.TryGetCastleAreaFromTerrainChunkScene()

		if (boolean == False)
		      = getControllableAreaIdBuffer.

		    System.Boolean boolean2 = ProjectM.CastleBuilding.CastleAreaConnectionsSystem.TryGetCastleAreaFromTerrainChunkScene()

		    if (boolean2 == False)
		    else
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem
	static System.Boolean TryGetCastleAreaFromTerrainChunkScene(Unity.Mathematics.int2 tileModelPosition, ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ControllableAreaIdBuffer> getControllableAreaIdBuffer, ProjectM.Terrain.ChunkSceneType sceneType, ProjectM.CastleBuilding.CastleArea& castleArea)

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromWorldTile(tileModelPosition) //(int2 worldTile)

		ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()

		System.Boolean boolean = terrainChunks.TryGetChunk()

		if (boolean != False)

		    System.Boolean boolean2 = getControllableAreaIdBuffer.HasComponent()

		    if (boolean2 != False)

		        [instruction error - managed method being called is null]
		        System.Int32 local15 = tileModelPosition.x
		        local15 -= boolean2
		        tileModelPosition -= boolean2

		        [instruction error - managed method being called is null]

		        Unity.Entities.DynamicBuffer`1<T> item = tileModelPosition.Item

		        System.Int32 length = tileModelPosition.Length

		        if (boolean2 < length)

		            ProjectM.Terrain.ControllableAreaIdBuffer item2 = tileModelPosition.Item

		            if (item2 == 0)
                        goto INSN_184BDB943
                    endif
		            terrainChunk. = tileModelPosition
		            ulong local20 = 0
		            terrainChunk. = item2

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		              = item2.
		            terrainChunk. = item2
		        else
		            System.Int64 local23 = 4
		            System.Object[] local24 = new System.Object[4]

		            if (local25 != 0)

		                if (local25 == 0)
                            goto INSN_184BDB974
                        endif
		            endif
                    
		            local24[0] = local25

		            System.Int32 length2 = .Length

		            if (length2 == 0)
                        goto INSN_184BDB853
                    endif

		            if (length2 == 0)
                        goto INSN_184BDB994
                    endif

		            INSN_184BDB853:
		            local24[1] = length2

		            if (length2 == 0)
                        goto INSN_184BDB8A0
                    endif

		            if (length2 == 0)
                        goto INSN_184BDB9B4
                    endif

		            INSN_184BDB8A0:
		            local24[2] = length2

		            if (length2 == 0)
                        goto INSN_184BDB8ED
                    endif

		            if (length2 == 0)
                        goto INSN_184BDB9D4
                    endif

		            INSN_184BDB8ED:
		            local24[3] = length2

		            System.String string = System.String.Format("CastleAreaConnection - LocalChunkTileIndex {0} is out of range of castleAreasBuffer.Length {1} for localChunkTilePosition: {2} and terrainChunk: {3}", local24) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        ulong local30 = 0
		        boolean.m_value = local30
		        boolean. = local30
		        boolean. = local30
		        boolean. = local30
		        ulong local31 = 0
		    endif
            
		    return local31
		    throw new System.NullReferenceException()

		    INSN_184BDB974:

		    INSN_184BDB994:

		    INSN_184BDB9B4:

		    INSN_184BDB9D4:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem
	static System.Boolean TryGetCastleAreaFromTileModels(ProjectM.TilePosition tilePosition, ProjectM.TileBounds tileBounds, ProjectM.Tiles.SpatialLookupParams spatialCastleAreaLookupParams, ProjectM.CastleBuilding.Placement.GetPlacementResult/MergedCastleAreasJobData mergedCastleAreasJobData, ProjectM.CastleBuilding.CastleArea& castleArea)
		ulong local5 = 0
		ulong local6 = 0

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		System.Int32 2 = 2
		ulong local10 = 0

		..ctor(local10, 2) //(Int32 capacity, Allocator allocator)

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item

		    T item2 = .Item
		      = .

		    ProjectM.CastleBuilding.Placement.GetPlacementResult.GetMergedCastleAreasForTileModel()
		    local6 += 1

		    System.Int32 length2 = .Length
		endif
        

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays(local5) //(Allocator allocator)

		if (keyValueArrays <= 0)
            goto INSN_184BDBDAF
        endif

		System.Boolean boolean = tileBounds.Contains()

		if (boolean == False)
            goto INSN_184BDBD90
        endif

		if (constant36 != spatialCastleAreaLookupParams)
            goto INSN_184BDBD90
        endif

		if ( != spatialCastleAreaLookupParams)
            goto INSN_184BDBD90
        endif

		tileBounds..ctor()

		INSN_184BDBD90:
		local6 += 1
		local6 += 8
		local6 += 36

		INSN_184BDBDAF:

		.Dispose()

		.Dispose()

		.Dispose()

		if ( == 0)
            goto INSN_184BDBE9E
        endif
		ulong local22 = 0
		spatialCastleAreaLookupParams. = local22
		spatialCastleAreaLookupParams. = local22
		spatialCastleAreaLookupParams.BoundsType = local22

		T value = .Value
		  = .
		  = .

		[instruction error - managed method being called is null]
		  = .
		spatialCastleAreaLookupParams.BoundsType.m_GlobalSystemVersion = value
		System.Int64 local26 = 1
		return local26

		INSN_184BDBE9E:
		ulong local27 = 0
		local26.m_value = local27
		local26. = local27
		local26. = local27
		local26. = local27
		ulong local28 = 0
		return local28



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.CastleBuilding.CastleAreaConnectionsSystem.<>GetEntityQuery_ForCastleAreaConnectionsJob_From()
		this.<>CastleAreaConnectionsJob_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.CastleAreaConnectionsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_CastleAreaConnectionsJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 constant14 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CastleAreaConnectionsJob", {'constant14' (constant value of type System.UInt16)}, local7, local8) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CastleAreaConnectionsJob_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleAreaConnectionsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCastleAreaConnectionsJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePlacementTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleAreaConnection>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Team>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePosition>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileBounds>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.NetworkedEntityModificationBuffer>()
		local4[5] = componentType6
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleAreaConnectionsSystem/HandledEvent>()
		local11[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisabledWaitingForTransform>()
		local11[1] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Tiles.DisabledTileModel>()
		local11[2] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.DisabledDueToTimeout>()
		local11[3] = componentType10
		entityQueryDesc.None = local11
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant56
		return componentSystem
		throw new System.NullReferenceException()


