Type: WorldAssetRoadGraphUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAssetRoadGraphUtility
	static ProjectM.Terrain.WorldRoadGraph BuildWorldRoadGraph(ProjectM.Terrain.WorldAsset worldAsset)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Collections.Generic.Dictionary`2<ProjectM.Terrain.TerrainTileMapData,ProjectM.Terrain.ChunkRoadGraph> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Terrain.TerrainTileMapData,ProjectM.Terrain.ChunkRoadGraph>()

		dictionary..ctor()

		if (local2 < dictionary)
		    ulong local5 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)

		        System.Boolean boolean2 = dictionary.TryGetValue(local5, local2) //(TKey key, TValue& value)

		        if (boolean2 == False)
		            System.Int32 3 = 3
		              = dictionary.

		            ProjectM.Terrain.ChunkRoadGraph chunkRoadGraph = ProjectM.Terrain.ChunkRoadGraphAuthoring.ConvertBlobAsset()
		            throw new System.NullReferenceException()
		        endif
                

		        Unity.Mathematics.int2 chunkCoordinate = dictionary.ChunkCoordinate

		        [instruction error - managed method being called is null]

		        .Add(local2) //(T& value)
		    endif
            
		    local2 += 1
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()
		System.Int32 4 = 4

		ProjectM.Terrain.WorldRoadGraph worldRoadGraph = ProjectM.Terrain.WorldRoadGraphBuilder.BuildWorldRoadGraph()
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BusStopId,System.Int32> busStops = worldRoadGraph.BusStops

		System.Collections.Generic.Dictionary`2/ValueCollection<ProjectM.Terrain.TerrainTileMapData,ProjectM.Terrain.ChunkRoadGraph> values = dictionary.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_182B22582
        endif

		.Dispose()

		INSN_182B22582:

		.Dispose()

		if (local24 != 0)
            goto INSN_182B22635
        endif

		.Dispose()
		return constant62
		throw new System.NullReferenceException()

		INSN_182B22635:


